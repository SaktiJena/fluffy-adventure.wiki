# System Design: Storage Best Practices

## Storage type
### How much and what types of storage do you require?
* Select [Cloud Storage](https://cloud.google.com/storage/docs/introduction) when you want to store data at scale for a low cost, and access performance is not an issue.

* Select [Persistent Disk](https://cloud.google.com/compute/docs/disks/add-persistent-disk) or [Local SSD](https://cloud.google.com/compute/docs/disks/local-ssd) when your compute applications need high-performance storage.

* Select [Filestore](http://select%20filestore%20for%20high-performance%20workloads%20that%20need%20read/write%20access%20to%20shared%20space.) for high-performance workloads that need read/write access to shared space.

* In situations with high-performance computing (HPC) or high-throughput computing (HTC), refer to our documentation on [using clusters for large-scale technical computing](https://cloud.google.com/architecture/using-clusters-for-large-scale-technical-computing?hl=en) for more information.

### Do you need active or archival storage?
* For data that will be served at a high rate with high availability, use the [Multi-Regional Storage](https://cloud.google.com/storage/docs/storage-classes#legacy) or [Regional Storage](https://cloud.google.com/storage/docs/storage-classes#legacy) class. For data that will be infrequently accessed and can tolerate slightly lower availability, use the [Nearline Storage](https://cloud.google.com/storage/docs/storage-classes#nearline) or [Coldline Storage](https://cloud.google.com/storage/docs/storage-classes#coldline) class. Please review [data retrieval and early deletion pricing](https://cloud.google.com/storage/pricing#archival-pricing) before deciding on a storage class.

### Are you looking to host static objects for web hosting? Are you using Cloud CDN (Content Delivery Network)?
* Use [Cloud CDN](https://cloud.google.com/cdn/docs) to improve static object delivery. Cloud CDN uses Google’s global external HTTP(s) load balancer to provide routing, health checking, and anycast IP support. Refer to our documentation on [setting up Cloud CDN with cloud buckets](https://cloud.google.com/cdn/docs/setting-up-cdn-with-bucket#send-traffic) to know more.

### What location(s) and type of data protection do you require?
* Regional protection is available by default, where data is stored in at least two zones within the selected region.

* Regional protection comes in two types: multi-region or dual-region. For multi-region, data is stored in two or more regions based on the broader geographical region you choose (e.g. United States). For dual regions, data is stored in two specifically-selected regions (e.g. Tokyo and Osaka). Right now, only a select combination of regions is available to select, with more customization options being planned for the near future.

* Refer to the [Cloud Storage bucket locations documentation](https://cloud.google.com/storage/docs/locations) to know more.

## Storage access patterns and types of workloads
### How do you plan on accessing your data?
* Data access patterns highly correlate to how you design your system performance. Cloud Storage provides scalable storage but isn’t an ideal choice when you’re running heavy compute workloads that need access to large amounts of data. For high-performance storage access, use [Persistent Disk](https://cloud.google.com/compute/docs/disks/add-persistent-disk).

### What are the object lifecycle operations ramp-up mechanisms?
* Each cloud storage bucket is provisioned with initial IO capacity (see [request rate and access distribution guidelines for details](https://cloud.google.com/storage/docs/request-rate)). It’s essential to plan a gradual ramp-up for these requests, and we recommend using exponential backoff while implementing retry logic to handle 5XX, 408, and 429 errors. For details, see the [Reliability Pillar](https://cloud.google.com/architecture/framework/reliability).

## Storage management
### Do you store and process sensitive data? How do you monitor and manage access?
* Make every bucket name unique across the entire Cloud Storage namespace. Do not include sensitive information in a bucket name and choose bucket and object names that are difficult to guess. Having entropy and randomness in bucket names, if possible, decreases the chance of [hotspotting](https://cloud.google.com/spanner/docs/schema-design#primary-key-prevent-hotspots).

* Ensure that your Cloud Storage bucket is not anonymously or publicly accessible.

### What are your object naming conventions?
* Using a random [object name](https://cloud.google.com/storage/docs/request-rate#naming-convention) gives you the highest level of performance and avoids [hotspotting](https://cloud.google.com/spanner/docs/schema-design#primary-key-prevent-hotspots). Use a more extended, randomized prefix for your objects wherever possible.

### Do you need to prevent data from being accessible to the public?
* Use [public access prevention](https://cloud.google.com/storage/docs/using-public-access-prevention) capabilities to prevent access at the Organization, folder, project, or bucket level.

### Do you want the requesting project to pay the access costs?
* You can use the [Requester Pays](https://cloud.google.com/storage/docs/requester-pays) feature for Cloud Storage, along with appropriately set up billing projects, to charge the requester for operation, network, and data retrieval costs. The owner still needs to pay for any storage or deletion charges.