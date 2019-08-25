# Introduction

This is our Data-Science project, in collabortation with the Israeli start-up `WeissBeerger` a.k.a. [Beverage Analytics](https://beverageanalytics.io/) - The leading Internet of Things (IoT) & Big Data Solutions for bars, breweries and soft drinks manufacturers.

WeissBeerger securely connects its clients' point of sale systems and lot sensors to the Beverage Analytics cloud so that the bar's data can start to be analyzed.  
We, serving as a data-science group, are requested to draw insights from this data (once it's been anonymized).  

## Task
Our main prediction task for the project is `occasion prediction`, out of the pre-defined occasions, we have to develop a model that is able to predict (with high accuracy) the table's occasion (why did the consumer come here?), given the table's order data.  

Decide on 6 categories or so of possible occasions in a bar/restaurant. These should be categories that are known and recognized in the food/beverage industry field.  
Example occasions:
- A romantic date
- A social event
- A business date
- ...

## Data
- The data comes in the form of table orders provided to us by bars
- The data comes in varied form since it comes from different sources (different bars across the world)
- Expect for a lot of missing features, the data received from the bar cannot always be trusted
- It is advisable to use metadata (external information) for feature engineering:
  - Demography
  - Special events throughout the year

### Food categories
Each `order_item` is categorized into one of the following categories:
1. Beer
2. Food
3. Liquer and alcohol
4. Soft drinks
5. Side dishes
6. Cocktails and wine

### Features
- `order_id`
- `order_time`
- ...

### Metadata
- Make sure to use external knowledge about events happening in the world:
  - Global events: national sports game, weather, ... (macro-events)
  - Personal events: local pub party, ... (micro-events)