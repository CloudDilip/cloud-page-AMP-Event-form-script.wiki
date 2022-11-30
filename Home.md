Welcome to the cloud-page-AMP-Event-form-script wiki!

First, let’s create a very simple HTML form. If you’ve never created forms in HTML, you can start with reading this short overview on [w3schools](https://www.w3schools.com/html/html_forms.asp). The form action method attribute specifies how to send form-data. In this case, we are using post, which appends form-data inside the body of the HTTP request (data is not shown is in URL).

The RequestParameter('PAGEURL') function reloads the page when the form is submitted, posting the form parameters back to the same page, which are then retrieved by the RequestParameter() AMPscript functions. The form has a hidden submitted field. If this value is set to true, which it would after submitting the form, it will trigger the evaluation of the AMPscript functions. Here is a simplified diagram to help you understand this concept:

Create form logic using AMPscript
Let’s start simple with creating a Sales Cloud Lead using the data collected in the form. The AMPscript needs to be placed at the top, as it should be evaluated upon form submission and prevent the form fields from being displayed after it’s been submitted. In the below script, we use the [CreateSalesforceObject](https://ampscript.guide/createsalesforceobject/) function to create a new Lead: