### Analyzer API User Documentation

#### Overview
This document outlines how to interact with the Analyzer API and its associated console application.

#### API Endpoints

- **Analyze Document**
  - **Method:** POST
  - **Endpoint:** `/analyze`
  - **Request Body:** JSON object with `FileLocation` and `ReturnImages` properties.
  - **Response:** JSON object containing analysis results.
  - **Usage:**
    ```csharp
    var request = new HttpRequestMessage(HttpMethod.Post, "/analyze");
    request.Content = new StringContent(JsonConvert.SerializeObject(new AnalyzeDocumentRequest("path/to/file", true)), Encoding.UTF8, "application/json");
    ```
  
- **Get Results**
  - **Method:** GET
  - **Endpoint:** `/results`
  - **Request Body:** JSON object with `DocumentId`.
  - **Response:** JSON object with pages and images.
  - **Usage:**
    ```csharp
    var request = new HttpRequestMessage(HttpMethod.Get, "/results");
    request.Content = new StringContent(JsonConvert.SerializeObject(new GetDocumentPagesRequest("documentId")), Encoding.UTF8, "application/json");
    ```

#### Console App

- **How to Run**
  ```bash
  dotnet run --file-location path/to/file --return-images true --output-folder path/to/output
  ```
  
- **Options**
  - `--file-location`: Path to the document file. Required.
  - `--return-images`: Boolean to indicate if images should be returned. Default is `false`.
  - `--output-folder`: Folder where images will be saved. If null, no images are saved.

#### Error Handling
- API returns standard HTTP error codes.
- Check the returned JSON for an `IsError` field for additional details.