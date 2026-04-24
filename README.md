# RROIP: Real-Time Revenue & Operations Intelligence Platform

An enterprise-grade Azure data platform for real-time hospitality analytics, modeled on the kind of system a company like Marriott International would operate for revenue management decisions.

## The problem

Hospitality companies traditionally run T+1 batch reporting — revenue managers make today's pricing decisions using yesterday's numbers. During demand spikes (events, weather disruptions, flight cancellations), this latency gap costs real money.

## The goal

Close the latency gap to sub-minute for booking, rate, and operational KPIs across a pilot set of properties.

## Stack

- Azure Data Lake Storage Gen2 with Delta Lake (medallion architecture)
- Azure Data Factory for batch orchestration
- Azure Databricks for PySpark transformations and Structured Streaming
- Event Hubs for real-time event ingestion
- Power BI for executive dashboards
- Unity Catalog for governance

## Status

Under active development. See commit history for progress.