
## Design Principles

### Simple and Focused Solely on Vector Data
Neighborly is designed with simplicity in mind, focusing exclusively on the storage and retrieval of high-dimensional vector data. This specialization ensures the system remains lightweight and efficient, avoiding unnecessary complexity.
Neighborly is intentionally designed without traditional database functionalities. Instead, it focuses solely on vector data. Users are encouraged to use a standard relational database like Postgres for other data needs. This decision helps maintain Neighborly's simplicity and performance, avoiding the overhead of traditional database features.


### Works as a Vector Library and a Vector Database
Neighborly serves dual purposes: it functions both as a standalone vector library and as a full-fledged vector database. This versatility allows developers to integrate vector functionalities directly into their applications or use Neighborly as an external service for managing vector data.

### Reasonably Fast
Performance is a key consideration in Neighborly's design. By optimizing for speed, the system ensures rapid storage and retrieval operations, which is crucial for applications requiring real-time or near-real-time vector data processing.


### Security 
Admins are encouraged to keep Neighborly servers behind firewalls and route-restricted to select authoritative servers utiling traditional network routing. This approach keeps Neighborly fast and simple while allowing flexibility for diverse security requirements.
We will evaluate the inclusion of ACLs or RBACs if there is a compelling case. 
Having said that, do have multitenant partitioning on the roadmap. 

