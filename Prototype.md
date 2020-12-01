# Welcome to the wbdv-f20-project-client-side wiki!

## Describe the API:

The application uses the GitHub Jobs API that allows you to search and view jobs. The API allows us to get JSON results over HTTP. It also supports pagination so we can fetch limited results based on requirements. 
Following is an example of the usage of the API
### Request Url:
 https://jobs.github.com/positions.json
### Request Type:
 GET
### Description:
 Search for jobs by term (description), location, full time vs part-time or any combination of the three parameters.
### Usage:
 https://jobs.github.com/positions.json?description=python&full_time=true

## Search Criteria:
We are providing an option to search based on any keyword as well as the location. There are 2 search bars for the same. In the first search bar one can enter the keyword and the location in the second search bar. For example, you can give Computer science in the first search bar and Boston in the second search bar which will fetch all the available computer science jobs in the Boston area from the API.


## Summary Results:
The results will be displayed in the same page in the form of cards. Each row will contain four cards and each card displays the icon, link to the details page, link to the company portal and the location. As mentioned in the requirements, the page will remain at the same URL even when we refresh. Additionally, we are displaying a load icon until the results get fetched and a default icon for the jobs without the company logo.

## Details Results:
The details page will give the detailed description about the job. It will show the details like the Icon, type of the job, how to apply. Additionally, the user will have an option to apply, tasks, requirements etc. Additionally it also has an option to apply for the job.

## Example Query:

1. Search using " Computer Science" and "Boston" in the first and second search bar respectively.
2. A list of jobs based on the search criteria would be displayed in the same page.
3. Based on your interests, you can click on any job of your choice and it will take you to the details page where you can go through the details of the page and apply.



