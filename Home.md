Welcome to the ro-visualisation wiki!

This wiki contains a collection of discussed standards, meeting notes, research findings, client conversations.

# Introduction

Specifically, the objectives of the project are to
- Gain insights into projects by creating interesting visualisations of project source code file size measures.
- Read commit history information from a PostgreSQL database table (commit date, commit message, commit author).
- Read file size data from a PostgreSQL database table (filename, line of code, non-functional lines of code)
- Investigate innovative ways to display commit history data.
- Create browser-based visualisations of source code commit histories.

G12-hc's ro-visualisation is built to support a PostgreSQL database passed into a visualisation library (TBD) to display metrics such as
- Commit Histograms.
- Pie Charts of commit frequency per commit authors.
- Bar Charts of range of lines of code in files.
- More Visualisations if wanted