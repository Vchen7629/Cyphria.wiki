### Health Checks 
All workers/fastapi expose these endpoints for health checks
- **Backend**: /health endpoint
- **Model Metadata**: /api/v1/info

### Logging
All logs are in structured json logs

1. **Text Classification Logs**:
    - timestamp: ISO 8601 timestamp of event
    - level: Log error, can be INFO, ERROR
    - service: "text-classification-worker"
    - pod: Kubernetes Pod Name
    - event_type: can be either classification, kafka_consume, or db_insert
    - message: short desc of the event
    - post_id: unique post identifier
    - subreddit: Subreddit post is from
    - predicted_category: xgboost predicted category
    - inference_time_ms: inference time in ms
      
2. **Sentiment Analysis Logs**:
    - timestamp: ISO 8601 timestamp of event
    - level: Log error, can be INFO, ERROR
    - service: "sentiment-analysis-worker"
    - pod: Kubernetes Pod Name
    - event_type: can be either sentiment_analysis, kafka_consume, or db_insert
    - message: short desc of the event
    - post_id: unique post identifier
    - subreddit: Subreddit post is from
    - sentiment: sentiment of keyword in post
    - inference_time_ms: inference time in ms
      
3. **Reddit Api Data Ingestion Logs**:
    - timestamp: ISO 8601 timestamp of event
    - level: Log error, can be INFO, ERROR
    - service: "api-ingestion-worker"
    - pod: Kubernetes Pod Name
    - event_type: can be either ingest or kafka_produce
    - message: short desc of the event
    - post_id: unique post identifier
    - subreddit: Subreddit post is from
    - latency: latency time in ms

### Metrics
This project uses prometheus and grafana to view metrics. Backend services
will expose metrics on a /metrics endpoint