# Wizard

The Wizard tool will support a workflow for performing multiple kinds of quantitative analyses on equivalent regions of interest (ROI) in a series of digital slides. 

## Concepts 

The main concepts are:

- **Project**: A set/series of digital slides which are assumed to come from the same tissue block. The slides are considered "equivalent" since they are from the same tissue block. Represented as a "Project" in Cytomine. 

- **Image**: A single whole slide image in a project. The image has associated data about where and how it was processed (department and protocol). Represented as an "Image" in Cytomine. An image belongs to a project. 

- **Annotation**: A closed selection of an ROI on an image. Represented as an "Annotation" in Cytomine. An annotation belongs to an image.

- **Annotation Group**: A set of annotations on the images in a project. There is only one annotation per image per group. The annotations are intended to be made on an equivalent location on each image, i.e. by selecting the corresponding tissue region on each of the images. A group is uniquely identified by its annotations. A group is valid if it contains one annotation per image of a subset of the images in a project, i.e. images in a project may be omitted.

- **(Analysis) Results**: Analyses are performed on a group, and the results belong to that group. There may be multiple sets of analysis results per group, i.e. for separate analyses such as HE, RGB, etc. 


## Workflow

A user will select a valid project (containing slides from the same block), and navigate to the wizard landing page from the project view in Cytomine. On the landing page, an overview of any previously created annotation groups for this project are displayed. The user can start creating a new annotation group, and is then directed to a page where the first "template" ROI annotation is selected. After confirming the selection, the next image in the project is displayed and the user may select an equivalent ROI, confirm their selection and continue until all the images have been annotated. After annotating all the images in the project, the user selects one or more analyses and is redirected to the wizard landing page where the results will appear when they are ready.

## Interfacing

### Frontend—middleware

#### Get available analysis types
Endpoint: `GET /availableAnalysisTypes`

Response:

```json
{
  "analysisTypes": ["he", ...]
}

```

#### Get analysis info for a given analysis
Endpoint: `GET /analysisInformation?analysisId=id`

Response:
```json
{
  "groupName": "<group Name>",
  "analysisId": "<analysis ID>",
  "annotationGroupId": "<group ID>",
  "status": "<pending, success, failure>"
}

```

#### Get analysis info for a given annotation group
Endpoint: `GET /analysisInformation?annotationGroupId=id`

Response:
```json
{
  "groupName": <Group Name>,
  "analyses": [
    {
      "analysisId": "<analysis ID>",
      "annotationGroupId": "<group ID>",
      "status": "<pending, success, failure>"
    },
    ...
  ]
}

```

#### Fetch analysis results
When clicking on a group, frontend needs to get analysis results:

Endpoint: `GET /analysisResults?groupId=id`


Response: 


```JSON
{
  [
    {
      "annotationId": <annotation ID>,
      "results": [
         {
           "name": "HE",
           "components": [
              {
                 "name": "H",
                 "components": [
                     { 
                         "name": "mean",
                         "val": 0.20421988842343536
                     },
                     { 
                         "name": "std",
                         "val": 0.20421988842343536
                     }
                 ]
              },
              {
                 "name": "E",
                 "components": [
                     { 
                         "name": "mean",
                         "val": 0.20421988842343536
                     },
                     { 
                         "name": "std",
                         "val": 0.20421988842343536
                     }
                 ]
              }
          ]
         },
         ...
      ]
    },
    ...
   ]
}
```

#### Export analysis results
Endpoint: `GET /exportAnalysisResults?groupId=<ID>`

Endpoint: `GET /exportAnalysisResults?groupId=<ID>&analyzeType=HE`

Response:
```json
{
  "data": "some data"
}

```

#### Fetch annotation group overview
On the wizard landing page, the list of groups belonging to the project is requested from middleware:

Endpoint: `GET /annotationGroup?projectId=id`

Response: 

```JSON
{
    "groups": [
      {
        "id": "<groupId>",
        "name": "<groupName>"
      }
      ...
    ]
}
```
#### Create new annotation group
When creating a new group, frontend needs to keep track of 
* the selected project, 
* which images belong to that project, and 
* the ids of the annotations which are made during the group's creation.

When all images in a project have been annotated, frontend sends a POST request to middleware to create the group:

Endpoint: `POST /annotationGroup`

```JSON
{
    "projectId": "<projectID>", 
    "annotations": [<annotation ids>],
    "name": "<groupName>"
}
```

Middleware stores the annotation IDs and related data (group ID, group name, project, creation timestamp) in the database. Frontend receives the generated group ID as response:

```JSON
{
    "groupId": <group ID>
}
```

#### Select analyses for annotation group
The user selects one or more analyses to perform on the group and send a request to middleware to start the analysis pipeline:


Endpoint: `POST /startAnalysis`

```JSON
{
    "groupId": <group ID>,
    "analysis": ["he", "rgb", ...]
}
```

Response: 202 Accepted

### Middleware—analysis backend

#### Get available analyses

Endpoint `GET /analysis/available`

Response:
```JSON
{
    "names": ["he", ...]
}
```

#### Begin analyses for annotation group
When an analysis request is received, middleware sends a request to analysis backend:

Endpoint `POST /analysis/analyze` 

```JSON
{
    "projectId": <project ID>,
    "analysisId": <analysis ID>,
    "annotations": [<annotation IDs>],
    "analysis": ["he", "rgb", ...],
    "callbackURLs":{
           "analysisResults": <URL>,
           "updateStatus": <URL>
           }
}
```

Reponse: 202 OK

(While the analyses are being done, analysis backend sends progress reports to /analysisResults.) 

#### Return analysis results
##### On success
When the analysis backend is finished with all the requested analyses, it sends a POST request to middleware:

Endpoint: `POST /analysisResults`

```JSON
{
   "analysisId": <analysis ID>, 
   "csv": <CSV string>,
   "annotations":   [
    {
      "annotationId": <annotation ID>,
      "results": [
         {
           "name": "HE",
           "components": [
              {
                 "name": "H",
                 "components": [
                     { 
                         "name": "mean",
                         "val": 0.20421988842343536
                     },
                     { 
                         "name": "std",
                         "val": 0.20421988842343536
                     }
                 ]
              },
              {
                 "name": "E",
                 "components": [
                     { 
                         "name": "mean",
                         "val": 0.20421988842343536
                     },
                     { 
                         "name": "std",
                         "val": 0.20421988842343536
                     }
                 ]
              }
          ]
         },
         ...
      ]
    },
    ...
   ]
}
```

Middleware stores the results in the database as belonging to the annotation group. 

##### On failure
If the analysis fails, analysis backend updates middleware:

Endpoint: `POST /analysisInformation` 

```JSON
{
   "analysisId": <analysis ID>, 
   "status": "failure"
}
