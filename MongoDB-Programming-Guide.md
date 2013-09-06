Under-construction!

This document explains how you can access MongoDB using IRIS Storage APIs.
Through this guide, you will be able to learn how to make various IRIS modules and applications with a persistent storage. As you might already know, MongoDB provides Java driver with various powerful APIs as a default. IRIS Storage APIs are very similar to that of MongoDB's Java APIs. However, we tried our best to provide the ease of programming on top of that by hiding some MongoDB specific information. 
Actually, there are two ways to program your modules or applications. First method is to use IRIS Storage Java APIs, and the other method is to use IRIS Storage REST APIs. 

**Java APIs for IRIS Storage**

In most cases, we recommend you to use Java APIs for module programming.  
`							
String dbName = "mydb";
							String collection = "test";
							Map<String, Object> data = new HashMap<String, Object>();
							data.put("key test", "value test");
							data.put("key name", "value justin");
							data.put("key age", "value 20");
							
							try {
								storageInstance.insert(dbName, collection, (Map<String, Object>)data);
							} catch (StorageException e) {
								e.printStackTrace();
							}
							data.clear();
							
							Map<String, Object> query = new HashMap<String, Object>();
							query.put("key test", "value test");
							
							try {
								List<Map<String, Object>> result = storageInstance.retrieve(dbName, collection, query);
								
								for(Map<String, Object> m : result) {
									System.out.println(m);
								}
							} catch (StorageException e) {
								e.printStackTrace();
							}
							
							query.clear();
							// This example#1 is for updating 
							Map<String, Object> key = new HashMap<String, Object>();
							key.put("key test", "value test");
							
							query = new HashMap<String, Object>();
							query.put("key age", "value 30");
							
							Map<String, Object> updateQuery = new HashMap<String, Object>();
							updateQuery.put("$set", query);
							
							try {
								storageInstance.update(dbName, collection, key, updateQuery);
							} catch (StorageException e) {
								e.printStackTrace();
							}
							
							try {
								List<Map<String, Object>> result = storageInstance.retrieve(dbName, collection, query);
								
								System.out.println("--------- updating with $set ---------");
								for(Map<String, Object> m : result) {
									System.out.println(m);
								}
							} catch (StorageException e) {
								e.printStackTrace();
							}
							
							key.clear();
							query.clear();
							updateQuery.clear();
							
							// This example #2 is for updating 
							key = new HashMap<String, Object>();
							key.put("key test", "value test");
							
							query = new HashMap<String, Object>();
							query.put("key age", "value 40");
							
							try {
								storageInstance.update(dbName, collection, key, query);
							} catch (StorageException e) {
								e.printStackTrace();
							}
							
							try {
								List<Map<String, Object>> result = storageInstance.retrieve(dbName, collection, query);
								
								System.out.println("--------- updating w/o $set ---------");
								for(Map<String, Object> m : result) {
									System.out.println(m);
								}
							} catch (StorageException e) {
								e.printStackTrace();
							}
							
							
							
							// insert 2 more data
							data.clear();
							data = new HashMap<String, Object>();
							data.put("key test", "value notest");
							data.put("key name", "value suzy");
							data.put("key age", "value 27");
							
							try {
								storageInstance.insert(dbName, collection, (Map<String, Object>)data);
							} catch (StorageException e) {
								e.printStackTrace();
							}
							
							data.clear();
							data = new HashMap<String, Object>();
							data.put("key test", "value torpedo");
							data.put("key name", "value Amber");
							data.put("key age", "value 28");
							
							try {
								storageInstance.insert(dbName, collection, (Map<String, Object>)data);
							} catch (StorageException e) {
								e.printStackTrace();
							}
							
							try {
								List<Map<String, Object>> result = storageInstance.retrieveAll(dbName, collection);
								
								System.out.println("--------- two more data inserted ---------");
								for(Map<String, Object> m : result) {
									System.out.println(m);
								}
							} catch (StorageException e) {
								e.printStackTrace();
							}
							
							query.clear();
							query = new HashMap<String, Object>();
							query.put("key name", "value Amber");
							
							
							try {
								boolean result = storageInstance.delete(dbName, collection, query);
							} catch (StorageException e) {
								e.printStackTrace();
							}
							
							try {
								List<Map<String, Object>> result = storageInstance.retrieveAll(dbName, collection);
								
								System.out.println("--------- after one data deletion ---------");
								for(Map<String, Object> m : result) {
									System.out.println(m);
								}
							} catch (StorageException e) {
								e.printStackTrace();
							}`
**REST APIs for IRIS Storage**

In most cases, we recommend you to use REST APIs for application programming.  