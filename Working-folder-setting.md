Project   
├─── src <- Stores source code which serves multiple scenarios  
│   ├─── preparation <- Data ingestion such as retrieving data from database  
│   ├─── processing <- Data transformation as source data  
│   └─── modeling <- include model training part but also evaluation part  
├─── test <- testing environment before deploy  
├─── model <- Storing intermediate result   
├─── data <- storing subset data for experiments  
│   ├─── lookup <- external table for lookup purpose  
│   ├─── raw <- local subset copy  
│   └─── processed <- manipulated data for shorten model training time  
├─── notebook  
│   ├─── eda <- Exploratory Data Analysis   
│   ├─── poc <- Proof-of-Concept for temporary purpose  
│   ├─── modeling <- Core part including model building and training  
│   └─── evaluation <- To demonstrate how good does the model  
├── reports  <- Generated analysis result, finding, visualization   
├── docs  <- project detail, requirement  
├── references  <- Data dictionaries, manuals, and all other explanatory materials.  