# Scalable Big-Data Sentiment Analysis Pipeline

## Overview

This project builds a scalable big-data system that ingests massive volumes of clothing-product reviews from Amazon, cleans and processes them, classifies the sentiment (positive/negative), stores the results for fast access, and visualises trends for business insights.
It leverages technologies like Apache Hadoop (HDFS), Apache Hive, Apache Spark with MLlib, and MongoDB, plus dashboards via Microsoft Power BI.

## Key Objectives

* Build an end-to-end pipeline using Hadoop, Hive, Spark MLlib and MongoDB.
* Ingest and preprocess unstructured text data (clothing-category reviews from Amazon) stored in HDFS.
* Use a machine-learning model (Logistic Regression) in Spark MLlib to classify reviews.
* Prepare text into numerical features via Tokenization, Stop-word Removal and TF-IDF.
* Persist processed predictions and summaries in MongoDB for fast retrieval and display.
* Visualise aggregated results (brand-wise sentiment, clothing category trends, recommendation patterns) with Power BI.
* Compare execution time and accuracy of the big-data solution versus a traditional single-node NLP system.
* Provide business insights that help companies understand customer feedback and improve their products and services.

## Architecture & Workflow

1. **Data Ingestion**: Raw clothing reviews from Amazon (Clothing category) are stored in HDFS via Hadoop.
2. **Preprocessing**: Spark cleans and transforms the text: tokenisation, stop-word removal, TF-IDF feature generation.
3. **Model Training & Inference**: A Logistic Regression model in Spark MLlib classifies each review as Positive or Negative with a probability score.
4. **Storage & Querying**: Results are written into MongoDB for flexible schema and fast queries; Hive tables support batch analytics over large datasets.
5. **Visualization**: Power BI connects to MongoDB/Hive to build dashboards for business users – e.g., sentiment by brand, category trends.
6. **Comparison & Insights**: Execution time and accuracy compared with a single-node NLP system; actionable feedback derived for business decisions.

## Technologies Used

* Apache Hadoop (HDFS)
* Apache Spark (MLlib)
* Apache Hive
* MongoDB
* Microsoft Power BI (or Tableau)
* Programming: Java (Full-Stack), Python (data processing)
* Tools: MySQL, Spring Boot, React, Bootstrap, Docker, Jenkins, AWS (optional)

## Dataset

The dataset consists of clothing product reviews from Amazon in the “Clothing, Shoes & Jewelry” category. The raw reviews are unstructured text which is stored in HDFS and processed in the pipeline. The dataset source (e.g., from UCSD Amazon review collection) supports large-scale sentiment classification. ([CSE at UCSD][1])
Sample JSON entries might look like:

```json
{
  "brand": "Nike",
  "category": "Clothing",
  "review": "The fabric feels premium and fits perfectly, but the colour faded slightly after two washes.",
  "rating": 4,
  "prediction": "Positive",
  "probability": 0.9152
}
```

```json
{
  "brand": "H&M",
  "category": "Clothing",
  "review": "The stitching came undone within a week and the material feels cheap.",
  "rating": 2,
  "prediction": "Negative",
  "probability": 0.8734
}
```

## Results & Business Impact

* The pipeline can handle high-volume unstructured review text in a distributed environment.
* Real-time retrieval of sentiment trends via MongoDB + Power BI enables decision-makers to respond quickly.
* Insights such as brand-wise sentiment distribution, clothing category-level issues, and recommendation patterns help improve products and marketing strategies.
* Comparison with a single-node NLP system demonstrates improved scalability and throughput.

## Future Enhancements

* Extend the model to support neutral-sentiment or multi-class emotions (e.g., “Very Positive”, “Neutral”, “Very Negative”).
* Implement real-time streaming ingestion (e.g., live social-media fashion reviews) using Spark Streaming or Kafka.
* Add multilingual support for reviews in different languages.
* Deploy as a micro-service for automated feedback monitoring and alerting.
* Incorporate more fine-grained clothing segments (e.g., men’s vs women’s, accessories) and deeper feature extraction (e.g., size/fit issues).

## License & Acknowledgements

This project is for academic and portfolio use. Feel free to adapt or extend it for educational purposes.
Thanks to the open-source big-data ecosystem and the publicly available Amazon review datasets for enabling large-scale sentiment research.


Author 
Dhruv Doshi.