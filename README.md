[Airbnb Reviews Scraper](https://apify.com/nifty.codes/airbnb-reviews-scraper?fpr=data)

This actor extracts Reviews in a List from Airbnb. It targets specific listing pages to collect guest feedback, ratings, and host interactions. Use this tool to analyze guest sentiment and property performance.

### Data Fields

| Field Name | Description | Example |
| --- | --- | --- |
| Listing ID | Unique identifier for the property | 12345678 |
| Review Text | The content of the guest review | The stay was wonderful and the view was great. |
| Review Rating | Numeric score given by the guest | 5 |
| Review Date | Date the review was posted | 2023-10-15 |
| Review Language | Detected language of the text | en |
| Reviewer Name | First name of the guest | John |
| Reviewer ID | Unique identifier for the guest | 9876543 |
| Reviewer Photo | URL to the guest profile image | [https://a0.muscache.com/im/users/1.jpg](https://a0.muscache.com/im/users/1.jpg) |
| Reviewer Location | Stated location of the guest | New York, NY |
| Host Name | Name of the property host | Sarah |
| Host ID | Unique identifier for the host | 5544332 |
| Host Photo | URL to the host profile image | [https://a0.muscache.com/im/users/2.jpg](https://a0.muscache.com/im/users/2.jpg) |
| Host Profile URL | Link to the host profile page | [https://www.airbnb.com/users/show/5544332](https://www.airbnb.com/users/show/5544332) |
| Host Is Superhost | Boolean status of the host | true |
| Host Response | Text of the host reply | Thank you for staying with us John! |
| Host Response Date | Date the host replied | 2023-10-16 |
| Review Highlight | Short summary or tag for the review | Great location |
| Collection Tag | Category assigned to the review | Cleanliness |
| Review Photos | Array of images uploaded by the guest | ["[https://a0.muscache.com/im/pictures/miso/1.jpg](https://a0.muscache.com/im/pictures/miso/1.jpg)"] |

### Input

- `urls`: Array of Airbnb listing URL strings. Use URLs that point directly to property pages.
- `maxItems`: Maximum number of reviews to extract per listing. Default is 100.

### Example Input

```
{
  "urls": ["https://www.airbnb.com/rooms/12345678"],
  "maxItems": 50
}
```

### Example Output

```
[
  {
    "listingId": "12345678",
    "reviewText": "Amazing apartment in the heart of the city.",
    "reviewRating": 5,
    "reviewDate": "2023-11-01",
    "reviewLanguage": "en",
    "reviewerName": "Alice",
    "reviewerId": "112233",
    "reviewerPhoto": "https://example.com/photo1.jpg",
    "reviewerLocation": "London, UK",
    "hostName": "Robert",
    "hostId": "445566",
    "hostPhoto": "https://example.com/host1.jpg",
    "hostProfileUrl": "https://www.airbnb.com/users/show/445566",
    "hostIsSuperhost": true,
    "hostResponse": "Glad you enjoyed it Alice!",
    "hostResponseDate": "2023-11-02",
    "reviewHighlight": "Sparkling clean",
    "collectionTag": "Value",
    "reviewPhotos": []
  },
  {
    "listingId": "12345678",
    "reviewText": "The check-in process was very easy.",
    "reviewRating": 4,
    "reviewDate": "2023-10-20",
    "reviewLanguage": "en",
    "reviewerName": "Bob",
    "reviewerId": "778899",
    "reviewerPhoto": "https://example.com/photo2.jpg",
    "reviewerLocation": "Paris, FR",
    "hostName": "Robert",
    "hostId": "445566",
    "hostPhoto": "https://example.com/host1.jpg",
    "hostProfileUrl": "https://www.airbnb.com/users/show/445566",
    "hostIsSuperhost": true,
    "hostResponse": null,
    "hostResponseDate": null,
    "reviewHighlight": "Easy check-in",
    "collectionTag": "Accuracy",
    "reviewPhotos": ["https://example.com/room.jpg"]
  }
]
```

### Want more from Airbnb?

This actor only covers **Reviews in a List**. The full **Airbnb Scraper** browser extension also includes **Properties in a List, Property Details, Property Availability, Host Details, Host Properties** with unlimited personal use, real-time scraping with your logged-in sessions, CSV/Excel/JSON export, field customization, and scheduled monitoring.

**[Get the Airbnb Scraper extension](https://nifty.codes/e/airbnb-scraper)**

### Disclaimer

This tool extracts publicly available data. Users are responsible for compliance with applicable terms of service.