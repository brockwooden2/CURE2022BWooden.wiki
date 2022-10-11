## Research Aim : 
Investigate if the popularity of databases (the number of citations of the database) impacts the availability of databases.

## Research questions: 

1. How many databases have a very high number of citations (more than 100 citations), a medium range number of citations (100 to 10 citations), low citation number (less than 10 citations), and no citations?

**Hypothesis** : The number of databases that have a medium range number of citations will be higher than the number databases that have a a very high number of citations, a low citation number & no citations.

**Methods** : Number of databases published with the different ranges of citations (0,<10,10-100,100+).

**Potential visualizations**: Histogram 

2. How many databases with a very high number of citations (more than 100 citations) are old databases (published more than 10 years ago) ?

**Hypothesis** : Databases published more recently would have a higher number of citations compared to databases published more than 10 years ago. 

**Methods** : Distribution of databases published 10 years ago according to the number of citations.

**Potential visualizations**: Histogram

3. Are databases with a high or medium number of citations less susceptible to be discontinued than databases with a low or no citations?

**Hypothesis** : Databases with a high or medium number of citations are equally less susceptible to be discontinued than databases with low or no citations

**Methods** : Percent of databases with a high or medium number of citations that were discontinued, compared to databases with low or no citations that were discontinued. 

**Potential visualizations**: Pie-chart or histogram

## Dataset description:

2282 entries (1 entry per database). Excluded the Databases never online and the Databases never archived in Wayback Machine.


## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- total_citations : Number of citations for the article(s) describing the database
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
- last_accessible_year : If the database is not accessible in 2022, date of the last accessible year archived in the wayback machine
