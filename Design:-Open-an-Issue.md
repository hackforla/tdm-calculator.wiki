### General Guidelines
* Anyone on the design team can [open an issue](https://github.com/hackforla/tdm-calculator/issues/new/choose).
* Use the "details" element in GitHub when uploading images, such as the one below. The purpose of this is to reduce the amount of vertical space occupied on GitHub issues and thus reduce the time spent scrolling down them. If users want to see an image, they can open the detail element by clicking it.
<details><summary>Click here!</summary>

![Alt text](https://github.com/user-attachments/assets/71af3c14-829f-447c-b3cf-4f6e756dc477)
</details>

Use can use the code below as a template for the "details" element.

```
<details><summary>Summary of the image</summary>

![Image alt text](URL of uploaded image)
</details>
```

You'll notice that the above image is pretty large. If you want to make your images take up less space, you can replace this image format that GitHub automatically uses...

```
![Image alt text](URL of uploaded image)
```

...with this format:

```
<img src="URL of uploaded image" width=500px>
```

And replace the "500px" with whatever image width you want. Then you can make the above super-wide image look like this:
<details><summary>Click here!</summary>

<img src="https://github.com/user-attachments/assets/71af3c14-829f-447c-b3cf-4f6e756dc477" width=500px>
</details>

### Sections
* Keep the title as short as possible. Titles should not be more than twelve words long.
* If one or more issues must be closed before the new issue can be worked on, include a Dependencies section at the top with the required issues listed in an unordered list.
* In the Overview section, explain what the requested task is in one sentence with the format "Please [requested solution] so that [design goal to be met]." For example, "Please design a sort icon so that users will know which column is being sorted."
  * Sometimes a specific solution will not be requested, in which case the format can be expressed as "Please [meet design goal]." For example: "Please design a way for users to know which column is being sorted."
* In the Details section, provide all available context that the designer can use to better understand the problem and possible solutions. This can include:
  * Who requested the issue
  * What problem caused the issue
  * Screenshots from the development site
  * Mockups from previous designs or similar ongoing issues
  * Constraints the designer's solution must meet
  * Details about the problem
* In the Action Items section, list any steps the designer must take to complete the task. Most of these will be automatically included in the selected template.
* In the Resources section, list the steps required to reproduce the design problem being described in the issue. Additionally, list links to resources that would help the designer solve the issue, such as:
  * Other GitHub issues that affect or are affected by the problem
  * TDM Dev site pages
  * Figma pages
  * Helpful research or design information
  * Other applications that have potential solutions

### Example Issue
```
### Dependencies
- #2013
```