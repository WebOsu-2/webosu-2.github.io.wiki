#### This page is dedicated to measuring and documenting the performance and carbon footprint of WebOsu-2 using [webpagetest.org](https://www.webpagetest.org/)
The purpose of this page is to compare performance stats from different versions, find out what is wrong, and hopefully fix performance issues in order to provide the ultimate customer satisfaction. This page also serves as historical documentation for the site's performance.

### Settings

| Field          | Value                        |
|----------------|------------------------------|
| Location       | Dulles, Virginia USA         |
| Connectivity   | 5000/1000 Kbps, 28ms Latency |
| Test Run Count | 3                            |
| Test Type      | Desktop                      |

### NOTES
- Any of the values with an asterisk (*) to the side of it means it should be improved.
- Any of the values with two asterisks (**) to the side of it means it is not ideal and should be fixed.

## V0.5.0

This is the first version in which the performance and carbon footprint of the site is measured and documented.

### Stats

| Field                    | Value   | Description                                          |
|--------------------------|---------|------------------------------------------------------|
| Time to First Byte       | .162s   | When did the content first start downloading?        |
| Start Render             | .400s   | When did pixels first start to appear?               |
| First Contentful Paint   | .449    | How soon did text and images start to appear?        |
| Speed Index              | 1.112s  | How soon did the page look usable?                   |
| Largest Contentful Paint | 3.574s* | When did the largest visible content finish loading? |
| Cumulative Layout Shifts | .282**  | How much did the design shift while loading?         |
| Total Blocking Time      | .182s   | Was the main thread blocked?                         |
| Page Weight              | 1,386KB | How many bytes downloaded?                           |
| Carbon Footprint         | .21g    | How eco-friendly is it?                              |

### Notes for this version
- There are too many layout shifts, this should be fixed.
- Image loading severely worsens the Largest Contentful Paint stat. Lazy-loading could be used to defer off-screen images from loading.
