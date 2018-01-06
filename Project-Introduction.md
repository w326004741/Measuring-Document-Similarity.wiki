# Project Introduction

### A JEE Application for Measuring Document Similarity

### Author: Weichen Wang

### G00329371


First of all, after the project is started, the first upload file to access UploadFileServlet will load initialization class DB4Oinit. The constructor of this class will load the local sample document test.txt from the ReadFile1 () function in the calling tool KShingle and save it to the DB4O database. The DB4O database locally creates a data document named document.yap in which all document objects are stored.

Document file object model exists in the project Document.java,

DocumentDao.java: document object Operation of the underlying database interface, used to abstract the Document object, abstraction of the database method.

DocumentDaoImpl.java: The document object on the underlying database operation of the underlying instance, used to provide operation DB4O database function interface.

DocumentService.java document object Abstraction of the service interface provided.

DocumentServiceImpl.java document object provides the service interface externally.

Upload documents will enter UploadFileServlet doPost function entry and access to upload the file database, and custom title, the document data stream is converted to a string to call the DocumentService checkDocumentAndSave () interface, which is used to calculate the upload documents and samples Document similarity, and save. Return jaccard similarity after normal, forwarded to message.jsp page and displayed.

The checkDocumentAndSave () interface in the DocumentService calls the algorithm tools KShing.java and MinHash.java, uses the minhash algorithm to calculate the similarity between the two documents, and then saves them to the db4o database and returns the similarity jaccard.
