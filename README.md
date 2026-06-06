[Booksmandala Productinfo Scraper](https://apify.com/getdataforme/booksmandala-productInfo-scraper?fpr=data)

## Introduction

The Booksmandala ProductInfo Scraper is a powerful tool designed to extract detailed product information from the Booksmandala website. This actor is ideal for users who need comprehensive data on books, including titles, authors, prices, and more, to support various research and business needs.

## Features

- **Comprehensive Data Extraction**: Retrieves detailed information about books, including title, author, ISBN, and more.
- **Reliable and Accurate**: Ensures high-quality data extraction with minimal errors.
- **Efficient Performance**: Quickly processes multiple URLs to gather data efficiently.
- **User-Friendly**: Easy to configure and use, even for those with minimal technical expertise.
- **Scalable**: Capable of handling large volumes of data requests.
- **Customizable**: Allows users to specify start URLs for targeted data extraction.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| startUrls | array | Yes | URLs to start with. | `[{ "url": "https://booksmandala.com/books/usle-diyeko-umer-68382" }]` |

## Example Usage

### Example Input JSON

```
{
  "startUrls": [
    {
      "url": "https://booksmandala.com/books/usle-diyeko-umer-68382"
    }
  ]
}
```

### Example Output JSON

```
[
  {
    "url": "https://booksmandala.com/books/usle-diyeko-umer-68382",
    "title": "Usle Diyeko Umer",
    "alternateName": "\u0909\u0938\u0932\u0947 \u0926\u093f\u090f\u0915\u094b \u0909\u092e\u0947\u0930",
    "author": "Buddhisagar",
    "authorUrl": "/author/buddhisagar",
    "coverType": "Paper Back",
    "price": null,
    "priceCurrency": "NPR",
    "availability": null,
    "isbn": "9789937746670",
    "pageCount": "258",
    "weight": "258 Pages",
    "language": "Nepali",
    "publisher": null,
    "edition": null,
    "description": "\u0906\u092b\u0942\u0938\u093f\u0924 \u0917\u093e\u0901\u0938\u093f\u090f\u0915\u093e \u0938\u094d\u092e\u0943\u0924\u093f\u0932\u093e\u0908 \u0936\u092c\u094d\u0926\u092e\u093e \u0909\u0924\u093e\u0930\u094d\u0928\u0947 \u092c\u0941\u0926\u094d\u0927\u093f\u0938\u093e\u0917\u0930\u0915\u094b \u0936\u0948\u0932\u0940 \u092e\u0928\u092e\u094b\u0939\u0915 \u091b \u0964 \u092a\u0941\u0938\u094d\u0924\u0915 \u0909\u0938\u0932\u0947 \u0926\u093f\u090f\u0915\u094b \u0909\u092e\u0947\u0930\u092e\u093e \u092a\u0928\u093f \u092c\u0941\u0926\u094d\u0927\u093f\u0938\u093e\u0917\u0930\u0915\u093e \u0938\u094d\u092e\u0943\u0924\u093f \u092a\u0922\u094d\u0926\u093e \u092a\u093e\u0920\u0915 \u0906\u092b\u094d\u0928\u093e \u092a\u0942\u0930\u094d\u0935\u0938\u094d\u092e\u0943\u0924\u093f\u0938\u092e\u094d\u092e \u092a\u0941\u0917\u094d\u0928\u0947\u091b\u0928\u094d\u2013 \u091c\u0939\u093e\u0901 \u0909\u0928\u0940\u0939\u0930\u0942 \u0928\u092a\u0941\u0917\u0947\u0915\u094b \u0927\u0947\u0930\u0948 \u0938\u092e\u092f \u092d\u0907\u0938\u0915\u0947\u0915\u094b \u0939\u0941\u0928 \u0938\u0915\u094d\u091b \u0964 \u090f\u0909\u091f\u093e \u092e\u093e\u0928\u093f\u0938 \u092f\u0924\u094d\u0924\u093f\u0915\u0948 \u0909\u092e\u0947\u0930\u0915\u093e \u0916\u0941\u091f\u094d\u0915\u093f\u0932\u093e \u0909\u0915\u094d\u0932\u093f\u0902\u0926\u0948\u0928 \u0964 \u0909\u0938\u0932\u0947 \u0905\u0928\u0947\u0915 \u0924\u0940\u0924\u093e\u092e\u0940\u0920\u093e \u0918\u091f\u0928\u093e\u0915\u093e \u091c\u0919\u094d\u0918\u093e\u0930 \u0924\u0930\u094d\u0928\u0941\u092a\u0930\u094d\u0928\u0947 \u0939\u0941\u0928\u094d\u091b \u0964 \u092f\u0938 \u092a\u0941\u0938\u094d\u0924\u0915\u092e\u093e \u092a\u0928\u093f \u0924\u094d\u092f\u0938\u094d\u0924\u0948 \u091c\u0919\u094d\u0918\u093e\u0930 \u091b\u0928\u094d, \u091c\u094b \u0938\u092c\u0948 \u092e\u093e\u0928\u093f\u0938\u0938\u093f\u0924 \u0917\u093e\u0901\u0938\u093f\u0928\u094d\u091b\u0928\u094d \u0964 \u0932\u0947\u0916\u0915\u0932\u0947 \u0932\u0947\u0916\u0947\u0915\u0948 \u091b\u0928\u094d \u0915\u0924\u0948- \u0938\u093e\u0907\u0915\u093f\u0932 \u0938\u093f\u0915\u094d\u0926\u093e \u0917\u094b\u0921\u093e\u092e\u093e \u0932\u093e\u0917\u0947\u0915\u093e \u0916\u0924 \u0905\u091d\u0948 \u091b\u0928\u094d \u0964 \u0938\u094b\u091a\u094d\u091b\u0941\u2013 \u0939\u0930\u0947\u0915 \u0938\u093f\u0915\u093e\u0907\u0915\u093e \u0916\u0924 \u0915\u0939\u0940\u0901\u0915\u0924\u0948 \u0930\u0939\u093f\u0930\u0939\u0928\u094d\u091b\u0928\u094d \u0964 \u0915\u0941\u0928\u0948 \u0926\u0947\u0916\u093f\u0928\u094d\u091b\u0928\u094d, \u0915\u0941\u0928\u0948 \u0926\u0947\u0916\u093f\u0901\u0926\u0948\u0928\u0928\u094d \u0964 \u092f\u0940 \u0938\u094d\u092e\u0943\u0924\u093f \u092e\u093e\u0924\u094d\u0930 \u0939\u094b\u0907\u0928\u0928\u094d, \u0932\u0947\u0916\u0915\u0932\u0947 \u0938\u0941\u0928\u093e\u0909\u0928 \u091a\u093e\u0939\u0947\u0915\u093e \u0916\u0924\u0939\u0930\u0942 \u0939\u0941\u0928\u094d \u0964",
    "imageUrl": null,
    "avgRating": null,
    "reviewCount": null,
    "stock": null,
    "soldBy": "Booksmandala Nepal",
    "genres": [],
    "moreByAuthor": [
      {
        "title": "Eklo",
        "url": "https://booksmandala.com/books/eklo-18596"
      },
      {
        "title": "Karnali Blues",
        "url": "https://booksmandala.com/books/karnali-blues-49722"
      },
      {
        "title": "Buddhisagarka Kabitaharu",
        "url": "https://booksmandala.com/books/buddhisagarka-kabitaharu-18603"
      },
      {
        "title": "Phirphirey",
        "url": "https://booksmandala.com/books/phirphirey-49728"
      },
      {
        "title": "Mero Pattu Mero Biralo",
        "url": "https://booksmandala.com/books/mero-pattu-mero-biralo-68728"
      }
    ],
    "similarBooks": [
      {
        "title": "Doctor Chitra",
        "url": "https://booksmandala.com/books/doctor-chitra-2773"
      },
      {
        "title": "Sinka Paunru",
        "url": "https://booksmandala.com/books/sinka-paunru-19142"
      },
      {
        "title": "Kalawati",
        "url": "https://booksmandala.com/books/kalawati-22549"
      },
      {
        "title": "Manab Sansar",
        "url": "https://booksmandala.com/books/manab-sansar-35885"
      },
      {
        "title": "Chhakalai",
        "url": "https://booksmandala.com/books/chhakalai-35898"
      }
    ]
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather data on book trends and consumer preferences.
- **Competitive Intelligence**: Monitor competitor offerings and pricing strategies.
- **Price Monitoring**: Track changes in book prices over time.
- **Content Aggregation**: Compile book information for content platforms.
- **Academic Research**: Collect data for literary studies and research projects.
- **Business Automation**: Automate data collection for inventory management.

## Installation and Usage

1. Search for "Booksmandala ProductInfo Scraper" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters.
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The output is a JSON array where each object contains detailed information about a book, including fields like `title`, `author`, `isbn`, `price`, and more. This structured format allows for easy integration with other tools and systems.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!