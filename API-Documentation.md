BYU News API
============
This is an API to get stories from the BYU News site.

**Version:** 1.0.0

**Contact information:**  
web-team@byu.edu  

**License:** [Apache 2.0](http://www.apache.org/licenses/LICENSE-2.0.html)

### /Stories
---
##### ***GET***
**Summary:** lists story data

**Description:** By passing in the appropriate options, filter the stories to get the one's you need.

**Example:** https://news-components.byu.edu/api/Stories?categories=2996&departments=all&tags=all

**Parameters**

_Order and capitalization do matter_

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| categories | query | A list of the category ID's, separated by a '+' (e.g. 2975+2996+2997). Specify "all" to include all categories. | Yes | string |
| tags | query | A list of the tag ID's, separated by a '+' (e.g. 37+99+354). Specify "all" to include all tags. | Yes | string |
| updated[min] | query | The starting date of the time period (in the format yyyy-mm-dd). | No | date |
| updated[max] | query | The ending date of the time period (in the format yyyy-mm-dd). | No | date |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | search results matching criteria | [ [Stories](#stories) ] |
| 400 | bad input parameter |

### /Story
---
##### ***GET***
**Summary:** returns a single story

**Description:** By passing in the appropriate options, filter the stories to get the one's you need.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| id | query | The story's ID. This can be found from the catagories API. | No | integer |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | search results matching criteria | [ [Story](#story) ] |
| 400 | bad input parameter |

### /CategoryCounts
---
##### ***GET***
**Summary:** Returns the number of story in each category.

**Description:** Lists the categories and the nubmer of stories in each category for a specified date range.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| updated[min] | query | The starting date of the time period (in the format yyyy-mm-dd). | No | date |
| updated[max] | query | The ending date of the time period (in the format yyyy-mm-dd). | No | date |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | search results matching criteria | [ [CategoryCounts](#categoryCounts) ] |
| 400 | bad input parameter |

### /Categories
---
##### ***GET***
**Summary:** Returns the each category and it's URL.

**Description:** Lists the categories and their URL.

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | search results matching criteria | [ [Categories](#categories) ] |
| 400 | bad input parameter |

### /TagCounts
---
##### ***GET***
**Summary:** Returns the number of story in each tag.

**Description:** Lists the tags and the nubmer of stories in each tag for a specified date range.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| updated[min] | query | The starting date of the time period (in the format yyyy-mm-dd). | No | date |
| updated[max] | query | The ending date of the time period (in the format yyyy-mm-dd). | No | date |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | search results matching criteria | [ [TagCounts](#tagCounts) ] |
| 400 | bad input parameter |

### /Tags
---
##### ***GET***
**Summary:** Returns the each tag and it's URL.

**Description:** Lists the tag and their URL.

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | search results matching criteria | [ [Tags](#tags) ] |
| 400 | bad input parameter |