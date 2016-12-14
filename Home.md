Welcome to the de.willert.crucible wiki!

# Contents
What does this template consist of? 
- First of all: you will get a PDF! (The Crucible export provides a text file only)
- page numbers
- proper header, footer

![[images/report-generated-titlepage.png]](images/report-generated-titlepage.png)

![[images/report-generated-toc.png]](images/report-generated-titlepage.png)

![[images/report-generated-content1.png]](images/report-generated-content1.png])

# Usage
## Configuration
Navigate to the administration backend. On The left hand side navigation find the `PDF Report` menu enty.
![[images/admin-menu-nav.png]](images/admin-menu-nav.png)

Here you can define variables for usage in the template.
![[images/admin-menu-config.png]](images/admin-menu-config.png)

## Generate Report
### Review
Open a review you want to generate a report for. Select in the `Tools` dropdown menu `Generate PDF Report`
![[images/review-tools.png]](images/review-tools.png)

![[images/review-tools-generate.png]](images/review-tools-generate.png)
### Simple
You will be redirected to the following page. Select one of the available templates.
![[images/report-generate.png]](images/report-generate.png)

On the next page the data from the review will be fetched and inserted into the template. 
Feel free to edit the content in the editor. Use the `Generate` button to create the PDF report.
![[images/report-preview-generate.png]](images/report-preview-generate.png)

The pdf will be generated and displayed in your browser.
![[images/report-generated-titlepage.png]](images/report-generated-titlepage.png)

If you want to change something use the `back`-button of your browser, change the content in the editor and generate again.
## Complex
If something goes wrong there might be some variables in the template that could not be replaced with content. Instead of failing the plugin provides a replace mechanism.
![[images/report-preview-unresolved.png]](images/report-preview-unresolved.png)

Type in a proper replacement for this variable and use the `Fix` button:
![[images/report-preview-unresolved-fix.png]](images/report-preview-unresolved-fix.png)

The variable will be replaced with your contents:
![[images/report-preview-unresolved-fixed.png]](images/report-preview-unresolved-fixed.png)

Use the `Generate` button to create the PDF report.
![[images/report-preview-generate.png]](images/report-preview-generate.png)

The content of the variable was replaced. Because it was placed on the very top of the document this might seem odd. But it was located there for demonstration purpose only.
![[images/report-generated-replaced.png]](images/report-generated-replaced.png)

# TODO
- [ ] simplify integration of additional user templates. 