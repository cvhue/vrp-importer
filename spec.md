# VRP CSV Importer Specification

## Overview
An interactive web application that allows users to upload CSV files containing vehicle routing problem (VRP) data, automatically converts them to Solvice VRP JSON format, processes them through the Solvice API, and displays optimized results with map visualization and downloadable outputs.

## Core Workflow
1. User uploads CSV file using ImportCSV React component
2. User maps CSV columns to VRP data fields
3. System automatically generates VRP request JSON
4. System calls Solvice sync API endpoint for optimization
5. Results displayed via map visualization with KPIs
6. Downloadable CSV results provided

## Technical Stack

### Dependencies
- `importcsv/react` - CSV upload and column mapping
- `solvice-vrp-solver` - VRP JSON generation and API integration
- MapLibre GL JS with https://maps.solvice.io/tiles/maplibre - Map visualization

### Authentication
- Uses `SOLVICE_API_KEY` environment variable for Solvice API authentication

## Data Structure

### Input CSV Format
Typical structure: one row per delivery job
- **Addresses**: Delivery location coordinates/addresses
- **Time windows**: Delivery time constraints
- **Job durations**: Time required per delivery
- **Resource shifts**: Vehicle/driver availability and working hours

### Column Mapping
Users map their CSV columns to VRP concepts through ImportCSV interface:
- CSV rows typically represent individual delivery jobs
- Flexible mapping allows for various CSV structures
- Common mappings: addresses → delivery locations, resource shifts → vehicles/drivers

## API Integration

### Solvice VRP Solver
- Automatic VRP JSON generation from mapped CSV data
- Synchronous API calls using existing solvice-vrp-solver dependency
- Direct results processing (no preview step)

## User Interface

### CSV Upload
- ImportCSV React component with column mapping interface
- Support for CSV, XLS, XLSX, TSV formats
- Smart mapping and validation features

### Results Display

#### Map Visualization
- MapLibre GL JS integration
- Vehicle routes displayed with different colors per vehicle
- Stop number sequence displayed along each route
- Base map tiles from https://maps.solvice.io/tiles/maplibre

#### Key Performance Indicators (KPIs)
- **Total Time**: Aggregate time across all optimized routes
- **Vehicle Utilization**: Total vehicles used vs. total available vehicles
- **Job Coverage**: Total jobs scheduled vs. total jobs that needed planning

#### Downloadable Outputs
- CSV format downloads of optimized results
- Include route details, stop sequences, and timing information

## Implementation Notes

### Data Flow
1. CSV Upload → Column Mapping → VRP JSON Generation
2. Solvice API Call (sync endpoint) → Results Processing
3. Map Rendering + KPI Calculation + CSV Generation

### Error Handling
- CSV parsing errors and validation feedback
- Solvice API error handling and user feedback
- Map rendering fallbacks

### Performance Considerations
- ImportCSV handles large datasets with virtual scrolling
- Synchronous Solvice API calls for immediate results
- Efficient map rendering for multiple routes

## User Experience
- Single-page workflow from upload to results
- No intermediate preview steps
- Immediate optimization and visualization
- Multiple output formats for different use cases