# VreeDB
A simple, fast, no dependency, Go powered Vector Database

VreeDB is a database project written in Go. It uses a k-d tree data structure for efficient search of nearest neighbors in a multi-dimensional space.

## Features

- Efficient nearest neighbor search using k-d trees.
- Easy to use
- Platform independent (when using Docker)
- Includes Classifiers (SVM / Neural Nets) - you can use the Database as Classifier (Pictures, Text, Sound etc etc)
- "Distanceaware" Filtering
- Supports multiple collections.
- Backup and restore functionality for collections.
- Thread-safe operations.
- persistance ON by default in an append-only file style

## Getting Started

These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

## Please use Docker to compile / install VreeDB:
- git clone https://github.com/spookieoli/VreeDB
- docker build -t vreedb .
- docker run -p 8080:8080 vreedb

Once up - you can access the UI at http://127.0.0.1:8080/
(WARNING! VREEDB IS IN EARLY ALPHA - DONT USE IT IN PRODUCTION!)

## Why Go?

We chose Go as our primary programming language for several compelling reasons. Firstly, Go's inherent efficiency and speed make it an excellent choice for handling the high-performance demands of database operations. Its powerful runtime efficiency ensures that VreeDB can manage extensive data processing tasks swiftly, which is crucial for real-time applications.

Secondly, Go's simplicity and clean syntax contribute to robust and maintainable code. This simplicity reduces the potential for bugs and enhances the security of the system, making Go a secure choice for developing reliable applications. Additionally, Go's strong typing and compile-time checks prevent many common programming errors, further boosting the system's security.

Another significant advantage of using Go is its excellent concurrency support. Go's goroutines and channels enable efficient handling of multiple tasks in parallel, which is vital for maintaining high performance under heavy loads. This capability allows VreeDB to perform optimally even during peak usage times, ensuring consistent performance and scalability.

