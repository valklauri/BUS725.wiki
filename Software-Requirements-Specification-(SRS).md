List of software needed:
* Twitter is an online news and social networking site where people communicate in short messages called tweets.
* Diacritics Remover. Online diacritics (non ASCII characters and accents) removal software.
* Vicinitas.Vicinitas helps track and analyze real-time and historical tweets.
* AWS Machine Learning. AWS has the broadest and deepest set of machine learning and AI services.
* AWS API Gateway. Amazon API Gateway makes it easy to create, publish, maintain, monitor, and secure APIs at any scale.
* AWS Lambda. AWS Lambda is an event-driven, serverless computing platform.
* MS Excel. MS Excel is a software that allows users to organize, format and calculate data with formulas using a spreadsheet system.


Technical Resources
* Twitter.com 
* latest 3200 tweets by @IlvesToomas, @realDonaldTrump, @BarackObama
* www.vicinitas.io
* https://pteo.paranoiaworks.mobi/diacriticsremover/
* CSV (Microsoft Excel).
* Machine learning model with AWS ML. 
* AWS Lambda function to call AWS ML in real time.
* AWS API Gateway endpoint to provide 
* Google Spreadsheet.


Project will be executed on the basis of the following correlated steps:
* Using https://www.vicinitas.io/ we downloaded latest 3200 tweets by @IlvesToomas, @realDonaldTrump, @BarackObama
* Filter out only tweets (no retweets).
* Since the lowest amount of Tweets by one of them was 827, limit every account to 827 tweets in our list, so the selection of the tweets is the same.
* Remove all links with regular expression "http\S+".
* Remove non-ascii (mostly Trump’s emojis) with https://pteo.paranoiaworks.mobi/diacriticsremover/
* Create CSV.
* Create machine learning model with AWS ML, confirm it works with good precision.
* Create AWS Lambda function with Node.js to call the AWS ML real-time predictions.
* Create AWS API Gateway endpoint to call AWS Lambda function in real time.
* Create Google Spreadsheet with macros to call endpoint and populate the spreadsheet with predictions.
