# CSV Tools: About the Program

The CSV Tools suite consists of two standalone command-line utilities built in Python. They have been designed to streamline common tasks related to CSV (Comma-Separated Values) file manipulation and data management. Whether you need to split a massive dataset into manageable chunks or perform quick data processing tasks, these tools provide a lightweight and efficient solution.

## csvsplitter

### What It Does

**csvsplitter** is a utility that takes a large CSV file and divides it into multiple smaller CSV files. This is particularly useful when:
- Working with very large CSV files that may not load easily into memory.
- Preparing datasets for batch processing or parallel workflows.
- Distributing data across systems that have file size or record count limitations.

### Key Features

- **Configurable Split Size:** Specify how many rows each output file should contain, ensuring that each chunk is sized appropriately for your use case.
- **Preservation of Header:** Automatically includes the header row in every split file, so that each file remains a self-contained CSV dataset.
- **Flexible Output:** Allows you to designate an output directory for the resulting files, giving you control over your file organization.

### Intended Users

csvsplitter is aimed at data analysts, engineers, and developers who work with large datasets and need a simple, reliable way to partition CSV files for further processing or analysis.

---

## csvprocessor

### What It Does

**csvprocessor** is a utility for performing various operations on CSV files. It focuses on making common CSV manipulations fast and accessible without the need for complex data processing frameworks. Use csvprocessor when you need to:
- Clean and reformat CSV data.
- Perform data transformations or aggregations.
- Prepare CSV data for import into databases or data analysis tools.

### Key Features

- **Data Cleaning:** Remove unwanted characters, normalize whitespace, or filter out erroneous rows.
- **Transformation Capabilities:** Reformat columns, merge data from multiple CSV sources, or compute simple aggregations.
- **User-Friendly Interface:** Designed with an intuitive command-line interface that provides clear options and helpful error messages.

### Intended Users

csvprocessor is targeted toward users who require a straightforward yet effective tool for on-the-fly CSV data processing. Whether you're a developer automating a data pipeline or an analyst needing to quickly clean up exported data, csvprocessor helps reduce manual preprocessing work.

---

## Overall Program Benefits

- **Simplicity:** Both tools are designed to be used directly from the command line with minimal configuration.
- **Portability:** Built using Python and packaged as standalone executables (via PyInstaller), they run on both Windows and macOS without the need for complex setup.
- **Efficiency:** Focus on core CSV operations means that tasks are completed quickly and with low overhead, making these tools suitable for integration into larger automation pipelines.

## Getting Started

To begin using these tools, follow these general steps:

1. **Installation:**  
   - Install the necessary dependencies (including PyInstaller and Pillow) as per the provided build instructions.
   - Build the executables using the supplied GitHub Actions workflow or manually via the command line.

2. **Usage:**  
   - Run `csvsplitter` with your large CSV file and desired options to partition your data.
   - Run `csvprocessor` with the appropriate flags to clean, transform, or analyze your CSV file.

3. **Integration:**  
   - Incorporate these tools into scripts or workflows to automate your CSV data management processes.

