<!-- wp:paragraph -->
<p>Pulling data from an API to use for data analysis may not be the first lesson you learn in dealing with data, but it is a fundamental skill in data analysis. Data Visualization tools now make accessing API data much easier, but those applications may come with some limitations. ETL tools such as Informatica or other analytics tools such as Alteryx offer additional flexibility. Still, eventually, you will run into the need to write a script to access your API data.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>I wrote a python script to help pull potential leads and customer data from their online software to support a small consulting business. This company was accessing the data with Power BI, but was looking to build better reporting and ultimately get better insights by aggregating more data. One step in solving their problem was creating a script to automate the data pulls.</p>
<!-- /wp:paragraph -->

<!-- wp:paragraph -->
<p>This script does the following:</p>
<!-- /wp:paragraph -->

<!-- wp:list -->
<ul><li>Uses argpase package to create terminal/command line arguments</li><li>Provides default arguments to pull data for the current month</li><li>Uses calendar package to determine the current month and last day of the month</li><li>Validates that the file parameter for the output ends with ".csv"</li><li>Exits the program if the query fails or no data is found</li><li>The program uses the pandas package to convert the JSON data to a pandas DataFrame and writes it to a CSV file</li><li>Provide a summary of the program execution</li></ul>
<!-- /wp:list -->

<!-- wp:image {"id":744,"width":840,"height":444,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full is-resized"><img src="https://paulmrichardson.com/wp-content/uploads/2021/08/2021-08-01_20-22-51.png" alt="" class="wp-image-744" width="840" height="444"/><br/><figcaption>How to use the script with command line argument. Important to document usage examples in your script. </figcaption><br/></figure><br/>
<!-- /wp:image -->

<!-- wp:image {"id":745,"width":841,"height":189,"sizeSlug":"full","linkDestination":"none"} -->
<figure class="wp-block-image size-full is-resized"><img src="https://paulmrichardson.com/wp-content/uploads/2021/08/2021-08-01_20-25-30.png" alt="" class="wp-image-745" width="841" height="189"/><br/><figcaption>Script summary output. Output can be suppressed with -v 0 script parameter.</figcaption></figure>

This script does not represent how to access all API's but it provides one example of a solution. A great place to get access API data and to get code examples is [Rapid API](https://rapidapi.com). I used rapidapi data to access some of the data necessary for my [Anime Recommendation Engine](https://paulmrichardson.com/portfolio/anime-recommendation-engine/).
<!-- /wp:image -->
