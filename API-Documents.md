### GPTService API Detailed Documentation

#### Token Statistics Endpoint (`/token/stat`)
- **Method**: POST
- **Description**: Counts the number of tokens in the text.
- **Request Body**:
  - `text` (string, required): The text content to be analyzed.
  - `encoding` (string, optional, default "cl100k_base"): Encoding standard.
- **Example Request**:
  ```json
  {
    "text": "Sample text to analyze",
    "encoding": "cl100k_base"
  }
  ```
- **Responses**:
  - 200: Successful response with token count.
  - 422: Validation error with details.

#### Knowledge Base Creation (`/knowledge/create`)
- **Method**: POST
- **Description**: Creates a knowledge base content index.
- **Request Body**:
  - `collection` (string, optional, default "default"): Collection name.
  - `texts` (array, optional): List of textual contents.
  - `metadatas` (array, optional): Metadata list.
  - `type` (string, optional, default "text"): Type of text (e.g., "text", "webbase").
  - `url` (string, optional): Web page URL for "webbase" or "webpdf" types.
  - `separator` (string, optional, default "\n\n"): Text separator.
  - `chunk_size` (integer, optional, default 2000): Size of text chunks.
  - `chunk_overlap` (integer, optional, default 0): Overlap size between chunks.
- **Example Request**:
  ```json
  {
    "collection": "default",
    "texts": ["Sample text"],
    "type": "text"
  }
  ```
- **Responses**:
  - 200: Successful index creation.
  - 422: Validation error with details.

#### Knowledge Base Search (`/knowledge/search`)
- **Method**: POST
- **Description**: Searches the knowledge base.
- **Request Body**:
  - `collection` (string, optional, default "default"): Collection name.
  - `query` (string, required): Query text.
- **Example Request**:
  ```json
  {
    "collection": "default",
    "query": "Search query"
  }
  ```
- **Responses**:
  - 200: Successful search result.
  - 422: Validation error with details.

#### Knowledge Base Listing (`/knowledge/list`)
- **Method**: GET
- **Description**: Lists the knowledge base.
- **Responses**:
  - 200: Successful listing of knowledge base.

#### Security
- **API Key**: Included in the header for authorized access.

This documentation provides a clearer description of parameters and example requests for each endpoint. For more detailed information, please refer to the official API documentation or the API provider's resources【12†source】.