# Flood Risk Mapping Geographic Information System (GIS)

This project is a Geographic Information System (GIS)-based application developed to map flood-prone and waterlogging risk areas in residential regions of Pekanbaru City. The system integrates field survey data, community perceptions, spatial analysis, and interactive web mapping to provide informative spatial visualization for flood mitigation and urban planning.

The project utilizes GIS technologies such as ArcGIS, OpenLayers, and Supabase to manage, analyze, and visualize spatial data related to waterlogging risks.

---

## Project Title

“Flood Risk Mapping in Residential Areas Based on Field Surveys and Community Perception in Pekanbaru City”

---

## Project Team

- Fikri Al Hashif (2355301073)
- Muhammad Isyan Maulana (2355301137)
- Rifqy Wafianerdza (2355301080)
- Muhammad Neshal Zuriel A (2355301140)

---

## Lecturer / Assistant Lecturer

- Mardhiah Fadli, S.T., M.T.
- Ahmad Ali Munawar, S.Tr.Kom.

---

## Institution

Informatics Engineering Study Program  
Politeknik Caltex Riau  
Academic Year 2025 / 2026

---

## Background

Pekanbaru City frequently experiences waterlogging problems during heavy rainfall seasons. Poor drainage systems, road damage caused by overloaded vehicles, uneven surfaces, and urban development contribute significantly to flood-prone conditions in residential areas.

This project aims to support flood mitigation efforts by integrating:
- Field survey data
- Community perception data
- Geographic Information System (GIS) analysis
- Spatial visualization

Through GIS technology, the project provides accurate spatial information to help governments, communities, and researchers understand flood-prone areas more effectively.

---

## Problem Statements

- How can flood-prone points in residential areas of Pekanbaru be identified and mapped using field surveys?
- How can Geographic Information Systems (GIS) integrate spatial data and community perception data for flood risk mapping?

---

## Project Scope

### Included
- Flood risk mapping in:
  - Sukajadi District
  - Sail District
  - Lima Puluh District
  - Pekanbaru Kota District
- Field survey data collection
- Community perception analysis
- Coordinate and slope analysis
- Spatial visualization using GIS technologies
- Interactive web map implementation

### Not Included
- River discharge analysis
- Rainfall prediction analysis
- Large-scale hydrological modeling
- Drainage network simulation

---

## Objectives

- Identify and map flood-prone locations in Pekanbaru residential areas.
- Analyze community perceptions regarding flood causes and impacts.
- Integrate survey and spatial data using GIS technology.
- Produce informative flood risk maps for decision support.

---

## Benefits

### Government
Provides spatial information for infrastructure improvement and flood mitigation planning.

### Community
Improves public awareness regarding flood risks and environmental conditions.

### Academic
Serves as a reference for GIS-based environmental risk mapping research.

---

## Technologies Used

### GIS & Mapping
- ArcGIS
- OpenLayers
- Georeferencing
- Spatial Analysis

### Backend & Database
- Supabase
- PostgreSQL
- PostGIS

### Frontend
- HTML
- CSS
- JavaScript

---

## Study Areas

The project focuses on several districts in Pekanbaru City:
- Sukajadi
- Sail
- Lima Puluh
- Pekanbaru Kota

A total of:
- 25 survey points per district
- 100 total survey points

were collected during field surveys.

---

## Survey Data Collected

The survey data includes:
- Geographic coordinates
- Flood duration
- Flood depth
- Surface type
- Ground slope
- Community perception
- Drainage conditions
- Field documentation photos

---

## GIS Workflow

### 1. Data Preprocessing
- Standardizing flood duration format
- Standardizing flood depth format
- Cleaning coordinate data
- Removing extra spaces
- Fixing capitalization inconsistencies
- Handling missing values

### 2. Georeferencing
- Applying real-world coordinates to map layers
- Integrating survey points with Pekanbaru base maps

### 3. Digitization & Editing
- Creating point layers for flood locations
- Creating road line layers
- Creating district polygon layers
- Applying thematic colors and categories

### 4. Spatial Analysis
- Flood distribution mapping
- Buffer analysis
- Flood overflow risk analysis
- Average flood analysis per district
- Surface depression categorization

### 5. Data Visualization
Interactive web maps and spatial visualizations are used to display:
- Flood-prone locations
- Flood categories
- Flood duration
- Drainage conditions
- Spatial patterns

---

## GIS Concepts Used

### Geographic Information System (GIS)
A computer-based system for collecting, managing, analyzing, and visualizing spatial data.

### Georeferencing
The process of assigning real-world coordinates to raster or map data.

### Spatial Analysis
Analysis techniques used to identify spatial relationships and flood risk patterns.

### Coordinates
Latitude and longitude data used for accurate spatial positioning.

---

## Previous Research References

This project references several previous studies regarding flood risk mapping in Pekanbaru City, including:
- GIS-based flood vulnerability identification
- Drainage and waterlogging studies
- Urban flood mitigation research

These studies support the methodology and spatial analysis approach used in this project.

---

## Implementation Result

The system implementation uses OpenLayers to display:
- Interactive home page
- Interactive GIS map page
- Flood point visualization
- Spatial layer overlays
- Survey information popups

---

## Features

- Interactive GIS web map
- Flood-prone point visualization
- Community perception integration
- Spatial flood analysis
- District-based categorization
- Buffer analysis visualization
- Responsive map interface

---

## Installation

Clone the repository:

```bash
git clone https://github.com/username/flood-risk-gis.git
```

Go to project directory:

```bash
cd flood-risk-gis
```

Install dependencies:

```bash
npm install
```

Run development server:

```bash
npm run dev
```

---

## Project Structure

```bash
flood-risk-gis/
│
├── public/
├── src/
├── data/
├── maps/
├── components/
├── package.json
├── vite.config.js
└── README.md
```

---

## Future Improvements

Potential future developments include:
- Real-time rainfall integration
- IoT flood monitoring sensors
- Mobile GIS support
- Drainage simulation integration
- Advanced hydrological analysis
- Real-time flood alert systems

---

## Conclusion

This project demonstrates the implementation of Geographic Information System (GIS) technology for flood risk mapping in Pekanbaru City. By integrating field survey data, community perceptions, and spatial analysis, the system provides informative flood risk visualization that can support mitigation planning, public awareness, and environmental management.

---

## License

This project was developed for academic and educational purposes at Politeknik Caltex Riau.
