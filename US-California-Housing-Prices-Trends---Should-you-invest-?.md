# Work in Progress. Write a good story here.

## DataSource - US California Housing Prices Dataset

| Some Trends   | Some More     | Some More     |
| ------------- | ------------- | ------------- |
| <a href="url"><img src="https://github.com/phoenix2082/punter/blob/master/images/housing/histograms/Households.png" align="left" height="230" width="230"/> |  <a href="url"><img src="https://github.com/phoenix2082/punter/blob/master/images/housing/histograms/Housing_median_age.png" align="left" height="230" width="230"/> | <a href="url"><img src="https://github.com/phoenix2082/punter/blob/master/images/housing/histograms/Latitude.png" align="left" height="230" width="230"/> |
| <a href="url"><img src="https://github.com/phoenix2082/punter/blob/master/images/housing/histograms/Longitude.png" align="left" height="230" width="230"/> | <a href="url"><img src="https://github.com/phoenix2082/punter/blob/master/images/housing/histograms/Median_house_value.png" align="left" height="230" width="230"/> | <a href="url"><img src="https://github.com/phoenix2082/punter/blob/master/images/housing/histograms/Median_income.png" align="left" height="230" width="230"/>  |
| <a href="url"><img src="https://github.com/phoenix2082/punter/blob/master/images/housing/histograms/Population.png" align="left" height="230" width="230"/>   |  <a href="url"><img src="https://github.com/phoenix2082/punter/blob/master/images/housing/histograms/Total_bedrooms.png" align="left" height="230" width="230"/>  | <a href="url"><img src="https://github.com/phoenix2082/punter/blob/master/images/housing/histograms/Total_rooms.png" align="left" height="230" width="230"/> |

The dataset we have longitude and latitude information. It is always pleasure to have location based dataset as it allows us to draw map and do further analysis. So see the scatter plot below which tell about distribution of dataset.

| Actual Map | Data Distribution | Data Distribution with alpha 0.1 |
| ---------- | ----------------- | -------------------------------- |
| <a href="url"><img src="https://github.com/phoenix2082/punter/blob/master/images/housing/locationmap/california-map.jpg" align="left" height="250" width="250"/>  | <a href="url"><img src="https://github.com/phoenix2082/punter/blob/master/images/housing/locationmap/california-orange.png" align="left" height="250" width="250"/>  | <a href="url"><img src="https://github.com/phoenix2082/punter/blob/master/images/housing/locationmap/california-orange-alpha-01.png" align="left" height="250" width="250"/>  |
 
 If you compare first image with second one, you can see almost all of california is covered. However second image shows all datapoint from which it is difficult to understand where the high density area. In third image we create by setting alpha 0.1 which means draw low density area lightly. From this we can infer that high density area are around bay area, Sacramento, Fresno, Log Angeles and San Diego. This seems like a good deduction for further analysis.

Alright next thing: **Median Income vs Median House Value Comparision**

<table>
  <tr>
   <th> **Median Income vs Median House Value** </th>
   <th> **Description** </th>
  </tr>
  <tr> 
   <td width="50%" align="center"> 
       <img src="https://github.com/phoenix2082/punter/blob/master/images/housing/median-income-vs-median-house-value.png" 
            align="left" height="250" width="250"/> 
   </td>
   <td width="50%"> 
    Well What is going on here ? First you can see there is a straight line around $500,000, because our dataset has upper cap on that value. You can also notice same for some other value. We need to get rid of those value from our dataset, otherwise we might get unexpected result during further analysis. 
   </td>
  </tr>
 </table>


Run "lien repl" command from project root directory and switch to namespace using below command:


    hello-bitly.core=> (in-ns 'hello-bitly.us_housing)
    #object[clojure.lang.Namespace 0x7fe87037 "hello-bitly.us_housing"]

Run following command to print data for various features in tabular method.

hello-bitly.us_housing=> (describe-nicely housingdatasets)
"creating decimal formatter for 2"
"creating decimal formatter for 6"

```
| :fname | :median_income | :total_bedrooms | :longitude | :population | :housing_median_age | :latitude | :median_house_value | :total_rooms | :households |
|--------+----------------+-----------------+------------+-------------+---------------------+-----------+---------------------+--------------+-------------|
|  count |          20640 |           20640 |      20640 |       20640 |               20640 |     20640 |               20640 |        20640 |       20640 |
|   mean |           3.87 |          532.48 |    -119.57 |     1425.48 |               28.64 |     35.63 |           206855.82 |      2635.76 |      499.54 |
|     sd |       1.899776 |      422.668093 |   2.003483 | 1132.434688 |           12.585253 |  2.135901 |       115392.820404 |  2181.562402 |  382.320491 |
|    max |        15.0001 |          6445.0 |    -114.31 |     35682.0 |                52.0 |     41.95 |            500001.0 |      39320.0 |      6082.0 |
|    min |         0.4999 |             0.0 |    -124.35 |         3.0 |                 1.0 |     32.54 |             14999.0 |          2.0 |         1.0 |

```

To view histograms for various features, run `lein repl` from project root directory and wait for repl to start. Once you see this:

```
   Exit: Control+D or (exit) or (quit)
 Results: Stored in vars *1, *2, *3, an exception in *e

hello-bitly.core=>

```

Switch to us_housing namespace:

```

hello-bitly.core=> (in-ns 'hello-bitly.us_housing)
#object[clojure.lang.Namespace 0x69dd4b48 "hello-bitly.us_housing"]

hello-bitly.us_housing=>

```

Run following command to generate histogram PNG images for all columns in project root directory.

```

hello-bitly.us_housing=> (save-histograms housingdata (butlast headers))

```