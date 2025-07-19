## Description and Content

The UniTED: A Unified Time Series Event Detection Repository (UniTED), powered by DAL, is a curated repository of datasets for the development and evaluation of time series event detection methods. It primarily includes labeled datasets, enabling consistent benchmarking and performance assessment across experiments. While the datasets can be accessed via raw files, it is recommended to use them through this R package, following the usage guidelines provided in the next section.


| Dataset | Labels  | Number of series | Content | Origin URL |
| ------- | ------- | ---------------- | ------- | ------ |
| UCI 3W | Yes | 649 | Oil well drilling | [UCI 3W](https://archive.ics.uci.edu/ml/datasets/3W+dataset) |
| UCR AA | Yes | 250 | Real data from human medicine, biology, meteorology, and industry | [UCR Archive](https://paperswithcode.com/dataset/ucr-anomaly-archive) |
| MIT-BIH | Yes | 4 | Real data from human medicine (ECG recordings from 47 individuals, sampled at 360 Hz, with over 110,000 annotations manually labeled by cardiologists) | [MIT-BIH Arrhythmia](https://archive.physionet.org/physiobank/database/html/mitdbdir/mitdbdir.htm) |
| Yahoo Labs | Yes |  | Yahoo Labs comprises four subgroups: A1, which features real data, and A2–A4, which include synthetic series with contextual anomalies and trend reversals | [Yahoo Labs](https://webscope.sandbox.yahoo.com/catalog.php?datatype=s&did=70) |
| NAB | Yes | 58 | Cloud services and synthetic data | [Numenta](https://github.com/numenta/NAB) |
| Gecco Challenge | Yes | 9 | Data collection for water quality monitoring | [Gecco Challenge 2018](https://www.spotseven.de/gecco/gecco-challenge) |



## Usage Example

The following usage example describes installing the package `united` and loading a series. This is the easiest and most recommended way to use the series contained in this repository.

```
#Install package
timeout <- options()$timeout
options(timeout=1200)
devtools::install_github("cefet-rj-dal/united", upgrade="never")
options(timeout=timeout)

#Load a series
data(ucr_ecg)
series <- ucr_ecg[[3]]

#Use the loaded series
summary(series)
plot(as.ts(series))
```

Other use examples: [UniTED Examples](https://github.com/cefet-rj-dal/united/tree/main/examples/)

### Series available in the package

List of series already available for loading through the package. For each series, the `data(serie_name)` function must be used, according to the usage example above. This will create a linked list with the same name as the dataset. When browsing through the list the last level will represent each series ready for use with the desired function.


| Dataset Identifier | Loading |
| ---------------- | ---------------- |
| UCI 3w Type 1 | `data(oil_3w_Type_1)` |
| UCI 3w Type 2 | `data(oil_3w_Type_2)` |
| UCI 3w Type 4 | `data(oil_3w_Type_4)` |
| UCI 3w Type 5 | `data(oil_3w_Type_5)` |
| UCI 3w Type 6 | `data(oil_3w_Type_6)` |
| UCI 3w Type 7 | `data(oil_3w_Type_7)` |
| UCI 3w Type 8 | `data(oil_3w_Type_8)` |
| UCR ECG | `data(ucr_ecg)` |
| UCR Internal bleeding | `data(ucr_int_bleeding)` |
| UCR Nasa | `data(ucr_nasa)` |
| UCR Power demand | `data(ucr_power_demand)` |
| MIT-BIH | `data(data(mit_bih_MLII)` |
| MIT-BIH | `data(mit_bih_V1)` |
| MIT-BIH | `data(mit_bih_V2)` |
| MIT-BIH | `data(mit_bih_V5)` |
| Yahoo Labs | `data(A1Benchmark)` |
| Yahoo Labs | `data(A2Benchmark)` |
| Yahoo Labs | `data(A3Benchmark)` |
| Yahoo Labs | `data(A4Benchmark)` |
| NAB Artificial with anomaly | `data(numenta_artificialWithAnomaly)` |
| NAB Real AWS Cloudwatch | `data(numenta_realAWSCloudwatch)` |
| NAB Real AdExchange | `data(numenta_realAdExchange)` |
| NAB Real known cause | `data(numenta_realKnownCause)` |
| NAB Real traffic | `data(numenta_realTraffic)` |
| NAB Real Tweets | `data(numenta_realTweets)` |
| Gecco | `data(gecco)` |

