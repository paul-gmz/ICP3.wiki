# Title: ICP3 (Hadoop Distributed File System (HDFS)/ MapReduce and Big Data Applications)
## Introduction
This is java MapReduce application which performs matrix multiplication. There are 3 classes - main, map, reduce. Main class sets the matrix configurations and executes map and reduce classes. Mapper reads the two output files M & N and maps it to key value pairs. Reducer reads the maps key value pairs output and reduces and performs the matrix multiplication.

### Input

There are two input files M and N. They have text values like " M,0,0,10.0" & " N,0,0,1.0" in separate lines where M is matrix name, 0 is 1st row, 0 is 1st col, 10.0 as the value. Suppose, we have a matrix M which has i number of rows and j number of cols, and a matrix N which has j number of rows and K number of cols. If we multiply matrix M and matrix N, we will have a new matrix P with a i number of rows and K number of cols.
* Main class
![](https://github.com/paul-gmz/ICP3/blob/master/documentation/mainClass.PNG)
Main class expects two arguments, one for input directory which has M and N files and the other Output directory where it saves the results of map reduce. It also configures maximum values for m, n and p. It then executes map and reduce class and saves the results into output directory.
* Mapper
![](https://github.com/paul-gmz/ICP3/blob/master/documentation/Map1.PNG)
Mapper 1st sets the value of m and p from the configuration that we set up in main class. It reads one line from the file M and N. It then splits by comma delimiter (input-> M,0,0,10.0 | output-> ["M","0", "0", "10.0"]). 
![](https://github.com/paul-gmz/ICP3/blob/master/documentation/map2.PNG)
If the first value is M meaning it's a line from M file, it goes through a loop from k=0 until k<p(1000). It sets the key as (i, k) where i is the 2nd value from the line and k is increasing as we go through the loop. It sets the value as (M, j, Mij) where M is matrix name (1st value of the line), j is 3rd value of the line and Mij is 4th value. And it does that for all the line of M files. If the first value is N meaning it's line from N file, it goes through a loop from i=0 until i<m(1000). It sets the key as (i, K) where K is the 3rd value from the line and i is increasing as we go through the loop. It sets the value as (N, j, Njk) where N is matrix name (1st value of the line), j is 2nd value of the line and Njk is 4th value. And it does that for all the line of N files.
* Reduce
![](https://github.com/paul-gmz/ICP3/blob/master/documentation/reduce1.PNG)
Sort and shuffles happens before reducer comes into play.
![](https://github.com/paul-gmz/ICP3/blob/master/documentation/reduce2.PNG)
Reduce class reads the maps output  as key and values. It splits the values by comma delimiter, for example (value- > (M,j,Mij), splittedArray -> [M, j, Mij]). It creates 2 HashMaps hashA and hashB. It loops through values and if the 1st value of splittedArray is M, it puts in hashA as (2ndValue, 3rdValue)(j, Mij). If the 1st value of splittedArray is N, it puts in hashB. As haspMap does not allow duplicates keys, so not all of them gets put in the hashA ans hashB. It goes though a loop from j=0 until j<n(100). If a hashA contains j, it gets the value or sets m_ij to 0, same with n_jk. and multiply the m_ij and n_jk into result and keep doing it and adding result. if result not equal to 0, it write the out put as (key from mapper with 2 values) and result 
as (x, y, z)
* Commands to run Mapreduce. 
![](https://github.com/paul-gmz/ICP3/blob/master/documentation/runningMap.PNG)
I ran the command to execute jar file to run mapReduce. It successfully completed. 
![](https://github.com/paul-gmz/ICP3/blob/master/documentation/successful.PNG)
### Output
* Output in Hue
![](https://github.com/paul-gmz/ICP3/blob/master/documentation/HueOutput.PNG)
# Limitation/Issues:
I haven't run into any issues while executing the mapReduce problem. However, it was difficult to grasp what the map and reduce classes was doing at first but after a few tries and doing it in paper it all made sense.

# References:
https://lendap.wordpress.com/2015/02/16/matrix-multiplication-with-mapreduce/


