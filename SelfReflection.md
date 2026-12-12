When first starting this course my comfortability with R, writing code and working with data was not great and oftentimes I found it very intimidating and most of the times didn't know where to start even though I did have some previous experience using R.
Throughout the semester, I became more comfortable writing my own code, identifying and fixing errors, understanding which functions to use when working with different datasets. 
	Over the semester I learned how and when to use several different functions and how to utilize them. Two specific skills I have particularly improved on are creating figures using ggplot and combining datasets using joins.
	Both of these were very helpful throughout the semester and my understanding got better as the semester went on especially when it came time for  the class project. 

Code using ggplot:

```r
ggplot(plot_data, aes(x = Estimate, y = Predictor)) +
  geom_point(position = position_dodge(width = 0.5)) +
  geom_errorbar(aes(xmin = Estimate - 1.96 * SE, xmax = Estimate + 1.96 * SE), orientation = "y", width = 0.3,
    position = position_dodge(width = 0.5) ) + scale_y_discrete(labels = c("DietVertebrates" = "Vertebrates", "DietTerrestrialPlants" = "TerrestrialPlants",
                                  "DietSeeds" = "Seeds", "DietNectar" = "Nectar", "DietInvertebrates" = "Invertebrates",
                                  "DietFruit" = "Fruit",
                                  "DietAquaticPlants" = "AquaticPlants",
                                  "DietAquaticAnimals" = "AquaticAnimals")) + geom_vline(xintercept = 0, linetype = "dashed") +
  labs( x = "Coefficient Estimate (Log-Odds)", y = "Predictor", title = "Effects of Diet on Bird Migration" ) + theme_classic() +
  theme(plot.title = element_text(hjust = 0.5)) +
  theme(axis.text.y = element_text(size = 11))
```

Thinking back to when I first started using R, my perception of error messages has changed quite a bit.
My immediate response used to be to give up and ask for help whenever I saw a red error message in the console.
However, I have since developed a much better understanding of how to interpret and troubleshoot errors and no longer see them as an immediate roadblock.

One specific moment that helped build my confidence and made me realize how much progress I had made in understanding R and coding was while working on worksheet 5. 
I spent a considerable amount of time stuck on one question but was determined to figure out the error on my own.
After a lot of trial and error, I eventually reached out to the TA for help, who informed me that there was actually an issue with the worksheet itself.
He had encountered the same error, and my code was, in fact, correct. 
This experience was reassuring because it made me realize that I understood the material better than I initially thought and that receiving an error message does not necessarily mean I have done something wrong.
Our class project and the data set we worked through gave me the most boost in my confidence. 
The dataset we started with was massive and initially quite intimidating, but when I look back on it now, 
I no longer see it that way. Throughout the project, I learned how to break down a large dataset into smaller,
more manageable components, identify the variables relevant to our research question,
and manipulate the data to meet the requirements of our analysis. Being able to take a large,
unfamiliar dataset and work through the entire process of cleaning, organizing, visualizing, 
and analysing the data made me realize how much I had learned throughout the semester. 
I now see myself as someone who is capable of coding and working with data, although I recognize that I still have a lot to learn.
Working with unfamiliar datasets and more complex functions can still feel intimidating,
especially when I do not know where to begin. However, I am much more confident in my ability to work through these challenges independently than I was at the beginning of the semester. 

One time I got stuck that has really stayed with me was during our class project, when my group and I were trying to incorporate phylogeny into our bird migration behaviour analysis.
Combining the phylogenetic tree data with the bird behaviour dataset was particularly challenging due to differences in how the data were formatted,
the presence of multiple phylogenetic trees within a single dataset, and the large size of both datasets, each containing over 9,000 data points.
This was frustrating because we had spent a considerable amount of time trying to find a solution without making much progress.
To overcome this challenge, I reached out to a TA who helped my group and me extract a single representative phylogenetic tree using a maximum clade credibility analysis. 
This allowed us to incorporate the phylogenetic data into our bird behaviour analysis. 
I found this experience particularly valuable because the TA introduced us to a method that we were previously unfamiliar with.
It also reinforced the importance of attempting to work through a problem independently before reaching out for additional support.
The next time I encounter a similar challenge, I would take the same approach by trying to get as far as possible on my own before seeking guidance from someone with more experience.

One concept from this course that changed how I think about ecological data was the importance of creating reproducible scripts.
Before this course, I was more focused on getting my code to run and obtaining the results I needed rather than considering whether someone else could follow and reproduce my analysis. 
I now understand the importance of organizing my code, annotating each step, and documenting any changes made to a dataset.
This is particularly important in ecological research because datasets are often large, complex, and collected from multiple sources.
Having a reproducible script allows other researchers to understand how the data were processed, verify the results, and potentially build upon previous research.

A real life situation where I expect to use what I have learned in this course is at my workplace.
Last summer, I worked for the Department of National Defence in the environmental department, where I was involved in wildlife monitoring and data collection.
Although I had opportunities to work with R, my understanding of coding and data analysis was fairly limited at the time.
When I return this upcoming summer, I feel that I will have a much better understanding of how to independently manipulate, 
visualize, and analyze ecological data. For example, I could apply the skills I learned in this course to analyze data collected from nesting bird surveys or trail cameras to investigate how species abundance or activity varies across locations.
I could use joins to combine datasets, filter and organize observations, and create figures using ggplot to communicate my findings.
One goal I have is to become more comfortable with statistical modelling in R before returning to work in May.
I plan to revisit the coding exercises from this course and work through relevant chapters of R for Data Science,
particularly those related to data transformation and visualization. I think the best way to continue building my confidence is through consistent practice and applying what I have learned to real world situations.
I am looking forward to returning to work with a stronger understanding of R and being able to contribute more independently to the data analysis process.

no generative AI was used at any stage of writing this refection
