1.6.5.2 데이터 로드

![스크린샷(20)](https://user-images.githubusercontent.com/112931848/191064845-3b909dee-e1f1-4b4c-a4b5-256013102723.png)

library(sf)
# change this to your file path!!!
shape <- st_read("C:/Users/Andy/OneDrive - University College London/Teaching/CASA0005/2020_2021/CASA0005repo/prac1_data/statistical-gis-boundaries-london/ESRI/London_Borough_Excluding_MHW.shp")

shape <- st_read("London_Borough_Excluding_MHW.shp")
summary(shape)
plot(shape)

![스크린샷(26)](https://user-images.githubusercontent.com/112931848/191065453-36eb179b-9cbf-438b-91be-c7dd4e660fcc.png)

![스크린샷(22)](https://user-images.githubusercontent.com/112931848/191065578-f1cba4f4-b57d-49ee-95f1-a6045f28bdba.png)

library(tidyverse)
#this needs to be your file path again
mycsv <-  read_csv("C:/Users/Andy/OneDrive - University College London/Teaching/CASA0005/2020_2021/CASA0005repo/prac1_data/fly_tipping_borough_edit.csv")
mycsv

![스크린샷(23)](https://user-images.githubusercontent.com/112931848/191065752-7d810dd3-07f4-4cc3-9035-8d8868a31f6e.png)

shape <- shape%>%
  merge(.,
        mycsv,
        by.x="GSS_CODE", 
        by.y="Row Labels")

![스크린샷(24)](https://user-images.githubusercontent.com/112931848/191065846-6fff0c0e-8459-404b-a80f-19119c7a8216.png)

shape%>%
  head(., n=10)

![스크린샷(25)](https://user-images.githubusercontent.com/112931848/191065919-ac8414ad-36d6-47cf-8e16-f64f07250ce1.png)

library(tmap)
tmap_mode("plot")
# change the fill to your column name if different
shape %>%
  qtm(.,fill = "2011_12")

Assignment#03

![스크린샷(27)](https://user-images.githubusercontent.com/112931848/191066009-9f8f5850-fefe-4384-94a5-8dbc21600863.png)


  
