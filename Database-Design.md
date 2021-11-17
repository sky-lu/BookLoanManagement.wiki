For some tables related to Application authentication and authorization, they are created automatically when I initialize the .Net core project. And I didn't include them here.

### Books                           
* Id(PK)
* ISBN
* BookTitle
* CategoryId(FK)
* AuthorId(FK)
* PublisherId(FK)
* Status
* DateCreated
* DateUpdated

### Customers
* Id(PK)
* Name
* Phone
* Email
* DateCreated
* DateUpdated

### Bookings
* Id(PK)
* ISBN(FK)
* CustomerId(FK)
* DateOut
* DateIn
* DateCreated
* DateUpdated

### Categories
* Id(PK)
* CategoryName

### Publishers
* Id(PK)
* PublisherName

### Authors
* Id(PK)
* AuthorName

