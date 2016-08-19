### For modelling species richness
1. Start with raw data retrieved using Data Retriever
2. Keep only surveys where `runtype==1` and `rpid==101`. These are defined in the bbs_weather table.
3. Drop all entries that is not identified to species or were considered hybrids. 
4. Drop all waterbird and nocturnal species. These are the following aou's:
    * 2880 or lower
    * Between 3650 and 3810
    * Between 3900 and 3910
    * Between 4160 and 4210
    * 7010
5. Combine subspecies into their base species. If there are two subspecies each with abundance 10, this will be changed to be 1 unique species with abundance 20. 
6. Keep only sites that have at least 25 years worth of observations AND environmental data between 1982 and 2013.  This does not have to be 25 years of continuous observations.

### NDVI Data
We use GIMMS NDVI data derived from AVHRR imagery. It includes quality flags which indelicate potential clouds, snow cover, or other data quality issues. Data is also available for two dates every month for the years 1982-2013. For each site we:  
1. Drop any value that has a quality flag of 4 or higher.   
2. Take the mean of the two monthly values to get 12 values for every year. (This could be the mean of just 1 value if the other from that month was dropped in step 1). 
