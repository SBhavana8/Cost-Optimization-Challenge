# Cost-Optimization-Challenge

To optimize the code we can use two types of storage systems
1. Cosmos DB for recent records.
2. Azure Storage Blob for older records

How It Works:
1. When a new billing record is created, it goes into Cosmos DB
2. Every day, a small Azure Function (timer job) runs.
3. It checks for records in Cosmos DB that are older than 3 months.
4. It copies them into Blob Storage (as .json files).
5. Once copied, it deletes them from Cosmos DB to save money.

When someone wants to read a record:
1. Your system first checks Cosmos DB.
2. If the record is not found there, it will then look in Blob Storage.
3. This way, old records are still available — just take 1–2 seconds longer.

Simple code:

```def get_billing_record(record_id):
    # Try Cosmos DB first
    record = cosmos_db.get(record_id)
    if record:
        return record 
    # If not found, try Blob Storage
    record_blob = blob_storage.get_blob(f"{record_id}.json")
    return record_blob
```

If we move 1.5 million old records out of Cosmos, your cost could drop by 50–70%.
