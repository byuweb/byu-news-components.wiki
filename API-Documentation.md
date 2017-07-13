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
***Order and capitalization do matter***

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| categories | query | A list of the category ID's, separated by a '+' (e.g. 2975+2996+2997). Specify "all" to include all categories. | Yes | string |
| tags | query | A list of the tag ID's, separated by a '+' (e.g. 37+99+354). Specify "all" to include all tags. | Yes | string |
| departments | query | A list of the department ID's, separated by a '+\' (e.g. 37+99+354). Specify "all" to include all departments. | Yes | string |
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

### /DepartmentCounts
---
##### ***GET***
**Summary:** Returns the number of stories in each departmnet.

**Description:** Lists the departments and the nubmer of stories in each tag for a specified date range.

**Parameters**

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| updated[min] | query | The starting date of the time period (in the format yyyy-mm-dd). | No | date |
| updated[max] | query | The ending date of the time period (in the format yyyy-mm-dd). | No | date |

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | search results matching criteria | [ [DepartmentCounts](#departmentCounts) ] |
| 400 | bad input parameter |

### /Departments
---
##### ***GET***
**Summary:** Returns the each department and it's URL.

**Description:** Lists the department and their URL.

**Responses**

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | search results matching criteria | [ [Departments](#departments) ] |
| 400 | bad input parameter |

### Models
---

<a name="stories"></a>**Stories**  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| StoryId | string |  | No |
| Title | string |  | No |
| FullUrl | string |  | No |
| MediaContact | string |  | No |
| WriterName | string |  | No |
| DatePublished | string |  | No |
| LastUpdated | string |  | No |
| IsFeatured | string |  | No |
| FeaturedImgUrl | string |  | No |
| Photos | string |  | No |
| Tags | string |  | No |
| TagIds | string |  | No |
| Departments | string |  | No |
| DepartmentIds | string |  | No |
| Categories | string |  | No |
| CategoryIds | string |  | No |

<a name="story"></a>**Story**  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| StoryId | string |  | No |
| Title | string |  | No |
| FullUrl | string |  | No |
| MediaContact | string |  | No |
| WriterName | string |  | No |
| DatePublished | string |  | No |
| LastUpdated | string |  | No |
| IsFeatured | string |  | No |
| FeaturedImgUrl | string |  | No |
| Photos | string |  | No |
| Tags | string |  | No |
| TagIds | string |  | No |
| Departments | string |  | No |
| DepartmentIds | string |  | No |
| Categories | string |  | No |
| CategoryIds | string |  | No |
| Body | string |  | No |

<a name="categoryCounts"></a>**CategoryCounts**  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ID | string |  | No |
| Category | string |  | No |
| Count | string |  | No |

<a name="categories"></a>**Categories**  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ID | string |  | No |
| Category | string |  | No |
| FullUrl | string |  | No |

<a name="tagCounts"></a>**TagCounts**  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ID | string |  | No |
| Tag | string |  | No |
| Count | string |  | No |

<a name="tags"></a>**Tags**  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ID | string |  | No |
| Tag | string |  | No |
| FullUrl | string |  | No |

<a name="departmentCounts"></a>**DepartmentCounts**  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ID | string |  | No |
| Department | string |  | No |
| Count | string |  | No |

<a name="departments"></a>**Departments**  

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| ID | string |  | No |
| Department | string |  | No |
| FullUrl | string |  | No |