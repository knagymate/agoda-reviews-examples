# Output fields of the Agoda Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `hotelId` | number | Hotel ID | `10637` |
| `hotelName` | string | Hotel name (only with aggregateRatings) | `Baiyoke Sky Hotel` |
| `hotelReviewId` | number | Hotel Review ID | **personal** |
| `rating` | number | Rating | `9.2` |
| `ratingText` | string | Rating Text | `Exceptional` |
| `reviewTitle` | string | Review Title | `Exceptional` |
| `reviewComments` | string | Review Comments | `Best value for money! Excellent location. Wonderful staff` |
| `reviewPositives` | string | Review Positives |  |
| `reviewNegatives` | string | Review Negatives |  |
| `reviewDate` | string | Review Date | `2026-12-09 02:36:19+07:00` |
| `checkInDate` | string | Check In Date | `2026-12-04 00:00:00+07:00` |
| `checkOutDate` | string | Check Out Date | `2026-12-08 00:00:00+07:00` |
| `reviewerCountryName` | string | Reviewer Country Name | `Philippines` |
| `reviewerCountryCode` | string | Reviewer country code, e.g. kr, de (Agoda reviews only) | `ph` |
| `reviewerName` | string | Reviewer Name | **personal** |
| `reviewerGroupName` | string | Reviewer Group Name | `Family with teens` |
| `reviewerGroupId` | number | Reviewer traveler type ID (1 Business, 2 Couple, 3 Solo, 4 Family with young children, 5 Family with teens, 6 Group) | `5` |
| `reviewerRoomTypeName` | string | Reviewer Room Type Name | `Deluxe Sky Zone` |
| `reviewerLengthOfStay` | number | Reviewer Length Of Stay | `4` |
| `reviewProviderText` | string | Review Provider Text | `Agoda` |
| `reviewProviderId` | number | Review provider ID (332 Agoda, 3038 Booking.com) | `332` |
| `reviewLanguage` | string | Language of the original review text as reported by Agoda (e.g. en, de, ko, zh-TW) | `en` |
| `originalReviewTitle` | string | Original review title before Agoda's translation (only for translated reviews) | `อยากให้ปรับปรุงไดร์เปาผมอย่างแรง` |
| `originalReviewComments` | string | Original review text before Agoda's translation (only for translated reviews) | `คือห้องราคาค่อนข้างแพงมันควรจะทำให้สมกับฐานค่าห้องนิดหนึ่ง…` |
| `reviewImages` | array | Photo URLs attached to the review | **personal** |
| `responderName` | string | Responder Name | **personal** |
| `responseDate` | string | Response Date | `2026-12-09 11:35:40.421000+07:00` |
| `responseText` | string | Response Text | **personal** |
| `agodaAggregateReviewScore` | number | Agoda Aggregate Review Score | `8.1` |
| `agodaAggregateDetailedReviewScore` | array | Agoda Aggregate Detailed Review Score |  |
| `agodaAggregateDetailedReviewScore[].id` | string | ID of the detailed review score category | `cleanliness` |
| `agodaAggregateDetailedReviewScore[].score` | number | Score of the detailed review score category | `7.9` |
| `bookingAggregateReviewScore` | number | Booking Aggregate Review Score |  |
| `bookingAggregateDetailedReviewScore` | array | Booking Aggregate Detailed Review Score |  |
| `bookingAggregateDetailedReviewScore[].id` | string | ID of the detailed review score category |  |
| `bookingAggregateDetailedReviewScore[].score` | number | Score of the detailed review score category |  |
| `agodaReviewsCount` | number | Agoda Reviews Count | `55125` |
| `bookingReviewsCount` | number | Booking Reviews Count |  |
| `combinedReviewScore` | number | Agoda's combined score across all review providers (only with aggregateRatings) | `8.1` |
| `combinedReviewCount` | number | Number of ratings behind the combined score (only with aggregateRatings) | `58773` |
