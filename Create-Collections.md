### Collection
A **Collection** in a vector database serves as a storage unit for vectors along with their associated payloads. This structure is fundamental for organizing and managing the data efficiently.

To initiate a new Collection, a POST request is sent to the API endpoint. This process is straightforward and can be accomplished by sending a request to the following URL:

POST http://<yourip>:8080/createcollection

The body of the request should include necessary details about the collection as shown in the example below:

```json
{
    "name": "sample",
    "distance_function": "euclid",
    "dimensions": 784,
    "wait": true
}
```

Here is the postman screenshot:

![Postman Create Collection Screen Grab](https://raw.githubusercontent.com/spookieoli/VreeDB/12-create-good-documentation-under-wiki/wiki/images/createcollection.png)