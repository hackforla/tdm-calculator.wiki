### What its about

The Calculation Engine page allows Admin users to view the calculation rules used by the TDM Calculator and the function bodies associated with those rules.

### URLS
- Dev URL: https://tdm-dev.azurewebsites.net/admin
- Prod URL: https://tdm.ladot.lacity.org/admin
- GitHub location:
- Figma Design:
  - Wiki: [TDM Calculator Figma Pages and Structure](https://github.com/hackforla/tdm-calculator/wiki/Figma)
  - Design Figma: 
  - Handoff Figma: 

### User Access
- Requires sign in: TRUE
- Can access page directly from URL: TRUE
- User Profile Required for Calculation Engine page: Admin
  - to see all pages that user types can access [TDM: Page Access by Role](https://docs.google.com/spreadsheets/d/1kzIV46hBB7IULKxaB0aY15sCRHa3j_Ksa9fj96BKaWI/preview)

### Issue label
- Issue Label on Issue tab: [p-feature: Calculation Engine Page](https://github.com/hackforla/tdm-calculator/issues?q=is%3Aissue+label%3A%22p-feature%3A+Calculation+Engine+Page%22)
- Issue label on Project Board: [p-feature: Calculation Engine Page](https://github.com/orgs/hackforla/projects/68/views/1?filterQuery=p-feature%3A+Calculation+Engine+Page)

### Screen shots of page

<details>
<summary>Calculation Engine screenshot</summary>

<img width="900" alt="Image" src="https://github.com/user-attachments/assets/9bafe6f4-4843-4314-b856-f94fff3eff50" />

</details>

### Technical Details

At the time the database architecture for the Application was created, we were referring to the artifact that would be created as a project. Since then the name of the artifact has been changed to TDM Plan in the Application, in order to differentiate between a user's real estate development project ("Development Project") and a TDM Plan. The database still refers to project when it means TDM Plan or project (e.g. Project Name or Name means TDM Plan name, Project Specifications means Development Project Specifications).

## Conceptual Overview 

The application is built around a _calculation engine_ - an algorithm that applies a hierarchical set of formulas to a set of input values to calculate a result. Each component of the calculation is stored in the database as a rule. Each calculation rule's _value_ is calculated by a javascript function that depends on the _value_ of its dependent (child) rules, so the entire graph is essentially a directed graph (tree) of calculation rules. When we get to the leaf nodes of this tree, they are simply values that have no children, and represent values that the user provides as input to the calculation. Somewhat arbitrarily, these leaf nodes are categorized as either _input_ rules or _measure (aka strategy)_ rules. This is specific to TDM and distinguish between development project specification inputs (like Development Project Name, Number of square feet of retail space, etc.) and TDM Strategies that earn TDM points.

There is currently only one set of rules that comprise the official TDM calculation, though we expect in the future to need to keep different versions of the overall calculation as the rules change over time once the application is in production. This will require keeping multiple sets of rules and keeping track of which rules were in effect for which TDM Plans.

## Calculation Implementation
Calculations and their rules are stored in the database. The database design allows for potentially keeping multiple different calculations, each with its own set of rules. The different calculations could be different versions for the same application, or potentially for entirely different purposes (such as calculating carbon credits or anything else that could use this type of engine). However, at this time there is only a single Calculation, represented by a single record in the Calculation database table (with calculationId = 1). 

A Calculation is comprised of a set of Rules.  There is one record in the Calculation table for each calculation.
Each rule in a calculation is stored as a record in the CalculationRule table in the database with a foreign key (calculationId) referring to the parent calculation. The database structure allows for the possibility of having different calculations, each with its own set of rules, but there is currently only one calculation. When a new calculation is started in the client application, the rules for calculation 1 are retrieved from the database and used to initialize a corresponding javascript array as a **rules** data structure for the calculation engine (implemented in javascript code on the client) to manipulate.

There are many columns in the CalculationRule table (and corresponding properties in the rule objects of the rules data structure in javascript), but to understand how the calculation works, we'll start with just a few of them:
* Code (alphanumeric) - identifies a rule within a calculation. These were assigned when rules were created and should not be changed, as they allow the client application UI to display specific rules where desired, and also allow rules to be linked to other rules.
* Name (alphanumeric) - This is the name of the rule that will be shown to the user in the UI (if the rule is visible to the user at all).
* Value (alphanumeric) - In the database, this value will always be null, but when the calculation engine runs on the client, this represents either an input provided by the user (for rules with a category of input or measure rules) or the result of the calculation for  rules with a category of calculation.
* Category (one of input, measure or calculation) - The rule's category. Input and Measure rules are values entered or selected by the user through the UI. Calculation rules perform a calculation one or more values from other rules as inputs. Then the rule is evaluated, the result is stored in the Value property of the rule object.
* DataType (one of number, string, boolean, or choice) - Indicates the data type of the value.
* FunctionBody (alphanumeric) - For calculation rules, this field contains the body of a javascript function to run to perform the calculation. The calculation body will include rule codes in double angle brackets that get replaced with the value of the corresponding rule to create a javascript function that is then run to perform the calculation for the rule.

You can view the rules in the application by navigating to the semi-hidden (i.e., there is no menu item to get to the page, but it is accessible to anyone) admin page at https://tdm.ladot.lacity.org/admin. The drop-down menu allows you to see the FunctionBody of any rule - a good one to start with is PTS_DIFFERENCE, which has the function body 
`
return <<PTS_EARNED>> - <<TARGET_POINTS_PARK>>;
`
PTS_DIFFERENCE is the end result of the entire calculation - the difference between the Earned Points and Target Points (the page UI displays the placeholders as a badge, though in the database placeholders are in double angle brackets).  When the calculation starts, it starts to evaluate the rule, and finds that it needs the values from two other rules, PTS_EARNED and TARGET_POINTS_PARK. So it determines that it first needs to evaluate these two rules before PTS_DIFFERENCE can be calculated, and then goes to each of these rules, in turn.  The placeholders for calculation rules are shown in green on the admin page, and in yellow for input or measure/strategy rules. The calculation recursively follows dependency rules until it encounter rules that do not depend upon other calculation rules. Placeholders that are input or measure rules are values entered by users and can be replaced by the user-provided value, allowing the calculation rule to be evaluated immediately, and pass its resulting value to any parent calculations that need its value.

## Calculating Applicability of a Rule

In addition to the calculation itself, there are a number of constraints about which rules are applicable under various circumstances. This is represented by the DisplayFunctionBody column in the database, which include a javascript snippet that is based on the values of other rules. This function is written to return true if a particular rule is valid based on other rule values.  For example, the CAR_SHARE_PARKING input rule has a DisplayFunctionBody of
`
return (!!<<LAND_USE_RESIDENTIAL>> || 
	!!<<LAND_USE_HOTEL>> || 
	!!<<LAND_USE_RETAIL>> || 
	!!<<LAND_USE_COMMERCIAL>> || 
	!!<<LAND_USE_WAREHOUSE>> ||
	!!<<LAND_USE_MEDICAL>> || 
	!!<<LAND_USE_OTHER>>) && (<<PARK_SPACES>> > 0);
`
This is evaluated by the calculation engine after the entire calculation is performed, and returns true if any of the LAND_USE_* rules are true and the PARK_SPACES rule value is > 0. This result tells the UI whether the input or measure rule should be enabled in the UI, preventing the user from applying rules that are not allowed under specific circumstance.  The most common situations for this calculation are situations where two or more rules are mutually exclusive, or where a rule is only applicable to specific land uses.

## Data-Driven User Interface

Most of the other fields in each rule are related to how the rule is rendered in the User Interface.  For example:
* The description column provides the HTML-formatted contents for a tooltip that applies to a rule.
* The link column provided a url if there is a related hyperlink providing more information about a rule.
* The units column is the text that should be shown as the units for a value (e.g. pts, parking spaces, sq ft).
* The calculationPanelId indicates which UI panel the rule should be rendered on,
* The displayOrder provides a column to control what order different rules are rendered within a UI panel.
* The minValue, maxValue and required fields indicate validation rules on inputs or measures that the UI should enforce.
* For rules with a dataType of "choice", the choices column is a JSON representation of an array of possible choices.

## Calculation Side-Effects
There are several situations where changing an input or strategy value is required to have a side-effect of changing one or more other inputs or strategies. This was originally implemented on the client in javascript, but Issue #2789 moved most of these side-effects to be represented in the 
database, to allow for versioning the calculation. The desired implementations are fairly detailed, so this section describes how side-effects are
represented in the rules, and enumerates each side-effect implemented in the current version of the calculation, along with an explanation of how
and why the side-effect is needed.

### How Side-Effects are Implemented
A side-effect supports making a change to one or more inputs or strategy rule values when a particular input or strategy is changed by the user. 

For example, when the "Affordable Housing" checkbox on the "Determine Project Level" page is checked, the Affordable Housing Strategy on the Strategies
page should automatically be set to "100% Affordable" to be consistent.  When the checkbox is unchecked, we don't really know what the Affordable Housing Strategy should be set to, so it will be set to "N/A".  Conversely, if the user changes the Affordable Housing Strategy selection on the Strategies Page to "100% Affordable", the Affordable Housing checkbox on the "Determine Project Level" page should be checked, but if a different Affordable Housing selection is made, the checkbox should be unchecked.  This can be represented by two side-effects, one that takes place when the user checks or unchecks the checkbox and one that is triggered when the user makes a different selection for the Affordable Housing Strategy.  To represent side-effects, we
added a `sideEffects` column to the `CalculationRule` table, which contains a JSON data structure defining what should happen when a rule's value is changed.  The data structure for changes to the Affordable Housing rule, i.e., the checkbox (code: AFFORDABLE_HOUSING) looks like this:
```
[
  {
    "value": true,
    "effects": [
      {"code": "STRATEGY_AFFORDABLE", "value": "4"} 
    ]
  },
  {
    "value": false,
    "effects": [
      {"code": "STRATEGY_AFFORDABLE", "value": "0"}
    ]
  }
]
```
This is an array of objects for each possible value of the AFFORDABLE_HOUSING rule. If the rule's value is changed to the
value indicated by one of the objects, then the `effects` array defines what other input or measure rule needs to be changed,
and what it's new value should be. `effects` is an array, since we might need to change the values of multiple other rules.
So in this example, if the Affordable Housing checkbox is checked (set to `true`), then the STRATEGY_AFFORDABLE drop-down 
should be set to value "4" (100% Affordable), or if the Affordable Housing checkbox is unchecked (set to 'false"), then the
STRATEGY_AFFORDABLE drop-down should be set to "0" (N/A).

To complete the example, the `sideEffects` column for the STRATEGY_AFFORDABLE rule (Affordable Housing Strategy) looks like this:
```
[
  {
    "value": "4",
    "effects": [
      {"code": "AFFORDABLE_HOUSING", "value": true} 
    ]
  },
  {
    "value": "default",
    "effects": [
      {"code": "AFFORDABLE_HOUSING", "value": false}
    ]
  }
]
```
When the Affordable Housing Strategy drop-down is set to "100% Affordable" (value "4"), we want to set the AFFORDABLE_HOUSING rule's 
value to true (checked).  If the drop-down is set to any other value (we use "default" as a fallback for any choice not explicitly
represented in any of the other objects in the array to avoid excessive duplication of objects that essentially define the same side-effect 
for several different values), then the checkbox will be unchecked.

The side effects currently implemented this way include:

- Affordable Housing Strategy: (described above)
- Affordable Housing Checkbox: (described above)
- Car Share Membership: When the Car Share Membership Strategy is set to "Blue LA", then the Car Sharing Electric Vehicle Strategy 
should be automatically checked. When the Car Share Membership Strategy is set to some other value, then the Car Sharing Electric
Vehicle Strategy should be automatically unchecked.

- Residential Package: 
  - When the Residential Package checkbox is checked, then the following other inputs should be made:
    - The Parking - Pricing/Unbundling strategy should be set to $220/mo
    - The Information - Encouragement Program should be set to "Education, Marketing & Outreach" if it is not already set to "Voluntary Behavior Change Program"
    - The High Occupancy Vehicles - HOV Program should be unchecked.

  - When the Residential Package checkbox is unchecked, then the following other input changes should be made:
    - The Parking - Pricing/Unbundling strategy should be set to "N/A".
    - The Information - Encouragement Program should be set to "N/A".
    - The School Package should be set to unchecked (since the Encouragement Program strategy is part of the School Package, it no longer applies).

  Note that it's not exactly clear what should happen when a package is "unapplied", since it might have an effect on the school package, and it's 
  not really clear whether Pricing/Unbundling and Encouragement should be set to "N/A", vs. some other value.

- School Package: 
  - When the School Package is checked, then:
    - The Information - Encouragement Program should be set to "Voluntary Behavior Change Program".
    - The High Occupancy Vehicles - HOV Program should be checked.
    - The Mobility Investment - Mobility Management strategy should be set to "$550,000-$699,999"
  - When the School Package is unchecked, then:
    - The Information - Encouragement Program should be set to "N/A".
    - The High Occupancy Vehicles - HOV Program should be unchecked.
    - The Mobility Investment - Mobility Management strategy should be set to "N/A"
    - The Residential or Employment Package should be unchecked, since the Encouragement Program is part of that package.

- Encouragement Program Strategy: When the value is set to "N/A", then the Residential or Employment Package and School Package should be unchecked. When it is set to "Education. Marketing & Outreach", then the School Package should be unchecked.

- Parking - Pricing/Unbundling: When the value is set to anything other than "$220/mo", then the Residential or Employment Package should be unchecked.

- Mobility Investment - Mobility Management: When the value is set to something less than "$550,000-$699,999", then the School Package should
be unchecked.

- High Occupancy Vehicle - HOV Program: When this is unchecked, the School Package should be unchecked.



## Performing Calculations and Saving as TDM Plans
When the user opens a new TDM Plan, the rules from the database are used to create an array of rules for the calculation engine to operate on.
The "empty" rules structure is used to construct the Wizard UI as described in the previous section. Initially there are no values in any of the input or measure fields, but then any time the user modifies any of the inputs, the entire calculation is run, and the resulting modified rules array will contain values for the rules used in the calculation. When a TDM Plan is saved, selected elements of the calculated rules array are saved in the Project table in the database, including a formInputs field that contains a JSON representation of all the input and measure rule values entered by the user.  

When a user later re-opens a TDM Plan, the empty rules array is again fetched from the database, and the formInputs field  from the project table is used to populate the resulting javascript rules array values for those rules, the calculation is run and the resulting rules array is again displayed in the Calculation Wizard.  The Projects table contains one record for each saved TDM Plan (referred to as project in the database/table), and is used to populate the My TDM Plans Page. This table also contains metadata about a TDM Plan, such as its visibility, status, dateCreated, dateLastModified, dateSnapshotted, dateSubmitted, author, etc.

## The Calculation Wizard
The user interface for working with TDM Plans is the **Calculation Wizard**. Though people commonly refer to this as the **Create TDM Plan Wizard**, because that is the label on the main menu item to create a new TDM Plan, it is also used to view or edit existing TDM Plans and perform many other operations that depend upon the Calculation Engine.

The Wizard currently consists of as many as five steps (or pages):
* Step 1: TDM Plan Information (Title: Welcome to Los Angeles’ Transportation Demand Management (TDM) Calculator)
* Step 2: Development Project Specifications (Title: Determine Project Level)
* Step 3: Target Points (Title: Calculate TDM Plan Target Points)
* Step 4: Strategies (Title: Select TDM Strategies)
* Step 5: TDM Plan Summary (Title: TDM Calculation Summary)

When the Wizard is opened, it first gets the calculation rules from the database as described above, which populates the Rules array at the client.
If the wizard is being opened for an existing TDM Plan, the TDM Plan's saved information is also loaded from the database. Its previously entered input values are used to populate the corresponding rule values in the Rules array, and the calculation engine runs to recreate the calculation in memory. Each page displays appropriate UI elements for viewing or editing specific rules.

When you save an existing TDM Plan, the project record in the database is updated with the modified values. If you save a new TDM Plan, a new record is created in the project table. The CRUD operations on the Project table also set the dateCreated and loginId fields when the record is first created and update the dateModified when any changes are made to the calculation.  The formInputs field is updated with any modified user inputs to the calculation, and some of these rule values (i.e., name, address, description, targetPoints, earnedPoints and projectLevel) are redundantly stored as separate columns in the Project table to make them easier to query.

The [Product Documentation](https://github.com/hackforla/tdm-calculator/wiki/Product-Documentation) section of this Wiki has pages for each step in the Create TDM Plan workflow. These Wiki pages briefly describe which rules are associated with each page.

The Project table also contains some other metadata about the TDM Plan, that are driven by executing various operations on the TDM Plan:
* dateHidden is filled in with the date on which a user hides a TDM Plan and resets to null if the TDM Plan is unhidden
* dateTrashed is filled in with the date on which a user "deletes" a TDM Plan and resets to null if the TDM Plan is removed from the trash before it is permanently deleted, 
* dateSnapshotted is filled in with the date on which a user hides a TDM Plan and resets to null if the TDM Plan is unhidden
* dateSubmitted is filled in with the date on which a user submits a TDM Plan
* archivedAt is filled in with the date on which a security admin archives a TDM Plan, and resets to null if the TDM Plan is un-archived
* droId contains the DRO id that an admin can set from the My TDM Plans Page
* adminNotes contains any admin notes that an admin can editfrom the My TDM Plans Page 
* dateModifiedAdmin is the date on which the adminNotes were last modified
These operations are mostly performed from the My TDM Plans Page, though many will probably be added to the TDM Calculation Summary Page of the Wizard at some point.