1. Whatever code modifications we made, everything should follow same style, techniques and patterns.  Always keep reusability in consideration while introducing new code blocks.  
1. Avoid distinct like a plague: Because it takes a lot of processing time  
`baseTable.join(
              mfrItems
                .join(mfrItemStatuses, usingColumn = "MfrItemStatusKey")
                .filter(mfrItemStatuses("MfrItemStatusName") === "Active")
                .select("MfrItemKey"),
              usingColumn = "MfrItemKey").distinct()`  
  - Notice that, here we are selecting a primary key column **MfrItemKey** which is guaranteed to be unique, so no need to apply distinct.  
  - Now, there may be case that by avoiding distinct you will have more rows in your result set but if you have subsequent join on this data set then those multiple result set will be automatically filtered out. Even in this case processing more rows takes less time than applying distinct.  
  - The best advice is before applying distinct first analyze whether you really need it or not.
2. If you need any kind of intermediate data frame, create meaningful class in _com.sentrana.noma.schemas.local_ package, please see usage from that package.  
3. For most of the use cases we should just use 
`data.cache`
Have a look at this document: http://spark.apache.org/docs/latest/programming-guide.html#which-storage-level-to-choose  
  - Do not choose specific storage level without strong arguments for such move and consult with other team members first.  
4. If after performing a dataframe query we need to select only a set of column from the result set, then opt out for dropping unwanted columns rather than selecting the desired ones.
  - See more here: https://community.hortonworks.com/questions/42715/spark-sql-drop-vs-select.html  
  - But if number of columns to drop is large, and you only need to get one or two columns, in that case do select rather than drop. Because it will make the code more readable. So sometimes we will have to sacrifice a bit performance for the sake of readability and further code maintainability.  
5. As a rule of thumb, try to avoid followings:
  - Distinct: Try to call Distinct at the very end as it is very performance sensitive.  
  - Union all: Less performance sensitive than distinct still better to avoid.  
  - Any kind of set operations such as "except".  
  - Avoid calling Actions(Collect, Count, Reduce etc.) on dataframe early in the computation as it will perform all the computational logic. Call actions at the very end, that way spark can optimize the query as necessary. More on actions: http://spark.apache.org/docs/latest/programming-guide.html#actions.   
  - But please remember, never sacrifice code correctness for sake of performance. Because an optimized code which produces incorrect result in some edge cases is still a wrong code. So only avoid the above points if you think that does not hurt code correctness.  
6. When to use joins and when not to: ## http://www.simonouellette.com/blog/spark-join-when-not-to-use-it  
