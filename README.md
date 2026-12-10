# Graph2VR
Graph2VR is an open-source virtual reality application for the interactive visualization, exploration, and analysis of RDF graphs and Linked Data. Users can explore graph structures, construct SPARQL queries visually, and interact with data in an immersive three-dimensional environment using VR controllers.

Graph2VR is built with Unity and connects to SPARQL endpoints using [dotNetRDF](https://dotnetrdf.org/). Originally developed as part of a doctoral research project at the University Medical Center Groningen (UMCG), the project continues to be developed at University Medicine Greifswald.

We drew inspiration from various tools for working with Linked Data and visualizing graphs. Virtual reality provides users with considerably more space to arrange and explore graphs than a 2D computer screen, which can help reduce the visual clutter often associated with 2D graph visualizations (so-called hairballs).

## Documentation

- [Graph2VR User Manual](https://doi.org/10.5281/zenodo.8040593): detailed instructions on how to use Graph2VR.
- [Graph2VR research paper](https://doi.org/10.1093/database/baae008): comparison with similar tools, insights into the design process, and results from our usability study.
- [Graph2VR Tutorial Series on YouTube](https://www.youtube.com/playlist?list=PLRQCsKSUyhNIdUzBNRTmE-_JmuiOEZbdH): introduction to navigation, interaction, and visual querying. The videos were recorded for an earlier version of Graph2VR and do not cover all recent features.
- [Scientific publications and presentations](PUBLICATIONS.md): further research and project resources.
- [Development and demo notes](DEMO_NOTES_2026.md): summary of recent development and demo changes.

For those new to Linked Data and SPARQL, we recommend Tim Berners-Lee's [TED talk "The next Web"](https://www.ted.com/talks/tim_berners_lee_the_next_web).


## Features

### Graph exploration and interaction

- Inspect nodes and their associated information.
- Expand nodes using incoming or outgoing predicates.
- Remove nodes from the visualization or collapse unconnected nodes.
- Compare different parts of the graph side by side.
- Move, rotate, and scale graphs in three-dimensional space.
- Build visual query patterns for SPARQL queries
- Use a (pretty bad) search function to add specific nodes to the visualization. (Or better, don't; it's really bad)
- Create new nodes and edges.
- Export RDF data in N-Triples format for reuse in other applications.
- Save and restore application states.

<img src="https://github.com/molgenis/Graph2VR/assets/49238704/45a87902-f7f3-43d7-8e38-d05b2a12bb35" width="400" alt="Graph exploration in Graph2VR">

### Visual SPARQL queries

- Construct SPARQL query patterns directly within the graph.
- Use grouping and ordering (`GROUP BY` and `ORDER BY`).
- Inspect generated queries and enable query logging.
- Explore and compare query results, including results displayed as stacked two-dimensional graphs.

<img src="https://github.com/molgenis/Graph2VR/assets/49238704/aa144a7e-96c6-474b-b8b4-a807d1b3e6b1" width="400" alt="Stacked graph query results">

### Graph layouts and analysis

- Arrange graphs using different layout algorithms.
- Use a Barnes–Hut force-directed layout for larger graphs.
- Identify communities using the Louvain algorithm.

<img src="https://github.com/molgenis/Graph2VR/assets/49238704/673d2008-c93b-4e8f-9505-3cdcb2ba52cd" width="400" alt="Graph layout examples">

### Media and 3D models

- Display images and external OBJ, STL, and PDB models on graph nodes at runtime.
- Visualize molecular structures from PDB files using different representations, including atoms, bonds, residues, chains, and cartoons.
- Capture high-resolution screenshots.

For example, the following RDF triple associates a node with a molecular structure:

```turtle
<https://example.org/insulin> <http://graph2vr.org/model> <https://files.rcsb.org/download/4INS.pdb> .
```

See [PDB_IMPORT.md](PDB_IMPORT.md) for additional information on PDB import.

### Installation

Download the appropriate package from the [latest release](https://github.com/AJKellmann/Graph2VR/releases/latest).

**Windows (PC VR)**

1. Download the Windows x64 ZIP archive.
2. Extract the complete archive, keeping its folders and DLLs together.
3. Run `Graph2VR.exe` with your VR headset connected to the PC.

**Meta Quest 2/3 (standalone)**

1. Enable developer mode on the headset ([device setup](https://developer.oculus.com/documentation/native/android/mobile-device-setup/)).
2. Download the Android ARM64 APK from the release page.
3. Sideload the APK using a tool such as [SideQuest](https://sidequestvr.com/download).
4. Launch Graph2VR from the headset's applications menu (sideloaded applications may be listed under Unknown Sources).

## Data Sources and Configuration

Graph2VR connects to SPARQL endpoints and supports configurations for Virtuoso, GraphDB, AllegroGraph, Apache Jena Fuseki, Stardog, Blazegraph, and generic SPARQL endpoints. Available operations depend on the endpoint and its configuration.

### Configuring Graph2VR

Copy [Settings.template.txt](Settings.template.txt) to `Settings.txt` and adjust the JSON configuration for your data sources, initial query, and preferences.

- **Windows:** Place `Settings.txt` next to `Graph2VR.exe`.
- **Standalone Quest:** Place `Settings.txt` in `sdcard/Android/data/com.Graph2VR.Graph2VR/files` on the headset. The application creates this directory when a save state is created.

If no settings file is provided, internal defaults are used.

The initial query must be a SPARQL `CONSTRUCT` query, represented as a JSON string in `initialSparqlQueryString`. SPARQL features that are not exposed through the visual query interface can still be used in the initial query, provided the endpoint supports them.

When using a standalone headset with a server running on a separate computer, configure the endpoint with a network address accessible from the headset rather than `localhost`.

### Hosting your own RDF data

A local or remote RDF triple store can serve as the backend for Graph2VR. For example, Virtuoso can be used to host RDF datasets and expose them via a SPARQL endpoint. A typical local Virtuoso installation exposes its SPARQL endpoint at `http://localhost:8890/sparql` and its administration interface at `http://localhost:8890/conductor`.

Small RDF files can be imported through the Virtuoso administration interface; larger datasets may require its bulk loader. Consult the documentation of your chosen triple store for installation, persistent storage, data import, and server configuration.

## System Requirements

### VR Headsets

Graph2VR supports HTC Vive (PC VR), Meta Quest 2, and Meta Quest 3 (PC VR and standalone).

Graph2VR uses OpenXR and requires two VR controllers. Other OpenXR-compatible headsets may also work, but compatibility has not been verified. Some newer features, such as screenshot capture, may not have corresponding controller bindings on the original HTC Vive controllers.

### PC Specifications

These are recommendations rather than systematically verified minimum requirements:

- **Memory:** 8 GB RAM or more recommended.
- **Graphics:** NVIDIA GeForce GTX 1060 (6 GB) or better recommended. Comparable graphics cards, such as the AMD Radeon RX 480, are expected to work but have not been tested.
- **Storage:** At least 4 GB of free disk space recommended.

More powerful graphics cards generally improve rendering performance and allow larger graphs to be visualized. 
Actual performance depends on graph size, structure, layout, and rendering settings. In our experience, the standalone Quest version can handle graphs containing several hundred RDF triples. 
This is not a fixed limit. PC VR is recommended for larger graphs.

### Software Requirements

- **Operating system:** Windows 10 or later for PC VR; standalone builds are available for Meta Quest 2 and Quest 3.
- **Unity (development only):** Unity 2021.2.15f1. Newer Unity versions may require changes to the project due to deprecated third-party packages.

## Building from Source

See [BUILDING.md](BUILDING.md) for build instructions.

## Citation

If you use Graph2VR in your research, please cite the software using the metadata in [CITATION.cff](CITATION.cff). For related scientific publications, see [PUBLICATIONS.md](PUBLICATIONS.md).

## License Information

**GNU Lesser General Public License v3.0 (LGPL-v3)**: The source code created by our team is licensed under LGPL-v3, which permits use, modification, and distribution, including for commercial purposes, as long as changes to our code are also shared under LGPL-v3. For more details, see the [LICENSE file](https://github.com/AJKellmann/Graph2VR/blob/master/LICENSE) in this repository.

The LGPL-v3 does not apply to third-party components, which may have their own licenses. The Software makes use of third-party libraries and software, including but not limited to DotNetRDF and Unity. If you plan to use Graph2VR, ensure compliance with all relevant licenses, including obtaining a commercial Unity license if applicable.

**As-Is**: This software is provided "as is" without warranty of any kind. Please check the [issue tracker](https://github.com/AJKellmann/Graph2VR/issues) for known bugs and missing features.
