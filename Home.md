Welcome to the ro-visualisation wiki!

This wiki contains a collection of discussed standards, meeting notes, research findings, client conversations.

# Introduction

## Functionality
G12-hc's ro-visualisation is built to support a PostgreSQL database passed into a visualisation library (plotly.js) to display metrics such as:
- Commit Histograms.
- Pie Charts of commit frequency per commit authors.
- Bar Charts of range of lines of code in files.
- More Visualisations if wanted
In a web-front end created with the aid a CSS library (Bootstrap.js).

## Technologies / Libraries
### Frontend

[Bootstrap](https://getbootstrap.com/) as a frontend toolkit
[Plotly.js](https://plotly.com/javascript/) used due to its high-level nature allowing front-end to be easier, being fit to our client brief

### Backend

Backend serves static content (HTML, JS, etc.), and responds to a requests from the frontend to send data. For our very simple purposes [FastAPI](https://fastapi.tiangolo.com/) should be more than enough, along with [psycopg2](https://www.psycopg.org/) to talk to the PostgreSQL database.

## Objectives
Specifically, the objectives of the project are to
- Gain insights into projects by creating interesting visualisations of project source code file size measures.
- Read commit history information from a PostgreSQL database table (commit date, commit message, commit author).
- Read file size data from a PostgreSQL database table (filename, line of code, non-functional lines of code)
- Investigate innovative ways to display commit history data.
- Create browser-based visualisations of source code commit histories.

The commit history data is obtained using a GitHub version control system API. You can explore
using the GitHub API to obtain your own data and populate the database yourselves, but this is not
the main priority for this particular project.

# Red Ocelot and Competa - Our Client
**Red Ocelot Ltd** is a software start-up associated with the University of Salford; **Competa b.v.** is a professional services company based in the The Hague, Netherlands. A team of developers from Competa are working with Red Ocelot to create Code Tuner a product owner workbench SaaS web application. Red Ocelot team members, at University of Salford, have published empirical research on product owner activities in agile projects, technical debt, cloud application architectures and software development methods.

# Example Visualisations
**Quote from our Client**:
"We[Client] are interested understand team commit behaviour during the life of a target project. Some project teams might be committing frequently, many times a day. Some teams will commit weekly other less frequently. By looking at commit history data, what can we learn about how team commit behaviour changes over the life cycle of a project. Can you find commit data that show different phases of a project lifecycle. For example, what frequency of commits occur at the initial “green field” design and development stage. Or, when the project is deployed to customers. Or, during maintenance of an established product."

"We[Client] are also interested to understand project file size. Red Ocelot, for example during a consulting engagement, has seen client code where one file is significantly larger than all the others. This could be a symptom of monolithic design. We are interested to understand these large file size disparities. We want to see file size visualisations that can emphasise these large disparities in individual file size. Consequently, visualising a frequency histogram of file size."

# Project Benchmarks
**Quote from our Client**:
"We would be interested in comparisons between the target source code repository and benchmark open source software projects available in GitHub. Create visualisations that allow the comparison of the target source code repository with benchmark projects. You might think about side-by-side displays or something more innovative. One project to visualise is the OpenBaraza, which is an open source application development framework."
