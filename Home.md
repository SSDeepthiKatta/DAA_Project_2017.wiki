**Welcome to the DAA_Project_2017 wiki!!!**  
 
**TEAM MEMBERS:**

SATYA SAI DEEPTHI KATTA

PRANATHI GOPIDI

RAKESH REDDY PALLEPATI

SANDEEP PABOLU

AKHILA KATTA


   
![](https://github.com/SSDeepthiKatta/DAA_Project_2017/blob/master/Screenshots/Q.1.JPG)    
   
![](https://github.com/SSDeepthiKatta/DAA_Project_2017/blob/master/Screenshots/Q.2.JPG)  
   

**Step 1.  CREATING TABLES**    
As described in the project description, we have created two tables.    
Table 1 gives the Vehicle details which is Vehicle ID, Vehicle Type and its ZIP Code. We have considered 5 zip codes of the locality.    
Vehicle ID is given to each vehicle available in the zip code.    
Vehicle Types are considered from the project description stating (1) for Ambulance, (2) for Fire Truck and (3) for Police Car.    
Example:    
In zip code 64179, one ambulance with vehicle ID- 7 and 3 Police Cars with vehicle Id’s 8, 9 and 10 are available.   
   
   
![](https://github.com/SSDeepthiKatta/DAA_Project_2017/blob/master/Screenshots/2.JPG)   
   
Table 2 is created with the same logic has table one implementing JTable importing JFrame Library.     
In this table, we have mainly concentrated in the distance between two zip codes.    
Example:    
Distance between zipcode1 (64151) and zipcode2 (63210) is 100.     
   
![](https://github.com/SSDeepthiKatta/DAA_Project_2017/blob/master/Screenshots/3.JPG)      
  

**Step 2. INPUT ZIPCODE**   
   
To extract the input value from the user, we have created a dialogue which questions the user to enter the location (i.e zipcode) for which the emergency vehicle needs to be dispatched.   
The dialogue box is created by importing javax.swing.JOptionPane. The input is given is stored in the  string.    
   
![](https://github.com/SSDeepthiKatta/DAA_Project_2017/blob/master/Screenshots/1.JPG)     
  
    
**Step 3. FINDING SHORTEST PATHS**  
   
Now the task to find the shortest paths from remaining zip codes available in the locality to the current location.   
  
![](https://github.com/SSDeepthiKatta/DAA_Project_2017/blob/master/Screenshots/illustrating%20diagram1.jpg)    
  
In order to implement a efficient algorithm, we have used DIJKSTRA’s algorithm which gives the minimum shortest path without leaving any vertex behind. The complexity of Dijkstra’s is very less and the accuracy of the algorithm is highly favorable.    
We displayed the shortest paths calculated from the given location the all other zip codes available in the locality using Dijkstra’s algorithm in the CONSOLE of Java Eclipse Software.
Screenshot is provided below.       
   
![](https://github.com/SSDeepthiKatta/DAA_Project_2017/blob/master/Screenshots/4a.JPG)   
   
  
**Step 4. AVAILABILITY CHECK**      
   
The significant part of the project is to check for the emergency vehicles available at the zip codes.    
As we have taken the given location as 64151 i.e, no vehicle is available at the location, so it needs to get the vehicle from the shortest distance location available.     
   
![](https://github.com/SSDeepthiKatta/DAA_Project_2017/blob/master/Screenshots/5a.JPG)      
  
Now, in order to get the availability, we have implemented a search function where the emergency vehicle type ( A, F or P ) is entered in the Search Dialogue Box.   
The zip codes are displayed along with the vehicle ID where the entered emergency vehicle is available.     
   
![](https://github.com/SSDeepthiKatta/DAA_Project_2017/blob/master/Screenshots/6a.JPG)     
    
We have displayed the results in the Console and also stored the values in the output text file.      
  
![](https://github.com/SSDeepthiKatta/DAA_Project_2017/blob/master/Screenshots/7.JPG)      
  
  
**Step 5. DISPATCH VEHICLE ALLOCATION**  

To dispatch the vehicle from the nearest location to the given location, minimum of the shortest paths is taken from the available vehicle locations.    
After getting the minimum distance location with the available emergency vehicle, corresponding vehicle ID emergency vehicle is dispatched to the given location.    
  
![](https://github.com/SSDeepthiKatta/DAA_Project_2017/blob/master/Screenshots/8.JPG)     
  
**References**  
[JTable Creation Video](https://www.youtube.com/watch?v=EbL1pj3tOgQ)   
[StackOverFlow](https://stackoverflow.com/questions/8265307/file-input-for-dijkstras-algorithm)   
[GeekForGeeks](http://www.geeksforgeeks.org/)  
