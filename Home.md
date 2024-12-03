Welcome to the ro-visualisation wiki!

This wiki contains a collection of discussed standards, meeting notes, research findings, client conversations.

# Introduction

## Functionality
G12-hc's ro-visualisation is built to support a PostgreSQL database passed into a visualisation library (TBD) to display metrics such as
- Commit Histograms.
- Pie Charts of commit frequency per commit authors.
- Bar Charts of range of lines of code in files.
- More Visualisations if wanted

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
Red Ocelot Ltd is a software start-up associated with the University of Salford; Competa b.v. is a professional services company based in the The Hague, Netherlands. A team of developers from Competa are working with Red Ocelot to create Code Tuner a product owner workbench SaaS web
application. Red Ocelot team members, at University of Salford, have published empirical research on product owner activities in agile projects, technical debt, cloud application architectures and software development methods.