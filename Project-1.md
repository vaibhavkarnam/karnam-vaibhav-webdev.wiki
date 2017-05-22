“Renting or Buying a house is such a pain!”, this what people think of when they want to search for houses. The process of renting and buying houses is indeed painstaking. It involves a lot of visits to look for property. It also involves brokers who usually demand hefty fees. This consumes a lot of money and more importantly time, which is limited for many people nowadays. The Application being developed eases the process of renting and buying property. It is being targeted for two main audience – people looking for houses i.e the buyers and people willing to rent or sell their houses i.e the sellers. The sellers list their properties for sale or rent on the application, where the buyers can look for houses as per their needs and contact the sellers for negotiation. Thus, the need for brokers is eliminated.

 Description of the proposed solution

The proposed solution can be used both by the home owners and the buyers to sell (or rent) or buy properties. The solution uses the Zillow API to turn the site to a mini real-estate portal. The high-level overview of the solution is as follows:
Each user creates a profile for themselves on the website. Property owners can upload a listing of the details their properties including pictures and their contact details. House hunters can view the listings and contact the house owners for further details.
Similarly, the buyers can include in their profiles, information about what kind of property they are looking for. House owners can identify potential buyers and contact them using this data. 
The website also allows for the property valuation of the listed properties. Comprehensive details such as property valuation charts, listings of comparable houses and market trend charts can be obtained by house owners to determine the selling price for their properties. 
Additionally, demographic data at the city and neighbourhood level such as the average cost per square feet can be obtained from the website and can be used by both home owners and buyers to get an estimate on the living expenses in the neighbourhood.
The website also makes it possible for the home buyers to post reviews about a property. These reviews can help other buyer make decisions on buying properties.

	The potential domain objects for this project are:
•	Property valuation: The value of a property is determined using the current market trends, the market value in the neighbourhood and value of comparable houses.   
•	Property details: Information about the property such as location, size, the number of beds/baths are given by the property owner.   
•	Neighbourhood data: Details of the neighbourhood such as distance to the nearest public transport station, crime rate, values of comparable houses in the neighbourhood are given to the users.  

	The potential human users for this domain are:
•	Administrator: Manages user accounts and can control the contents being posted on the website.     
•	Anonymous: Has limited access to the property details, neighbourhood data and comparable houses.    
•	Property owner: Can upload his/her property details and obtain information on comparable houses, market trend charts and home evaluation charts.   
•	Property buyer or potential tenant: Can view property details, contact details of the property owner, neighbourhood data and comparable houses.     

	User goals accomplished by this website are:     
•	Property owner:      
o	Can obtain an estimate on the value of the property and set the selling rate accordingly.    
o	Can view the details of similar properties and current market trends.   
o	Can identify potential property buyers or tenants using their profile data.   
•	Property buyer or potential tenant:   
o	Can view a list of properties based on the requirements stated in the user profile.   
o	Can view the market trends and the value of similar properties in the neighbourhood.   
o	Can get access to the contact details of property owners of the properties they are interested in.   

	Relationships of human users with other users:
•	A potential buyer or tenant views the property details uploaded by the property owner.  
•	A property owner identifies potential buyers using their profile data.

	Relationships of human users with domain objects:   
•	A property owner gets his property valuated.   
•	A property owner displays his property details to potential buyers.   
•	A property owner can view neighbourhood data and market trends.   
•	A property buyer can view the details of the property he is interested in.  
•	A property buyer can view the neighbourhood data and comparable houses.  

	Relationships of domain objects with other domain objects:  
•	Neighbourhood data is obtained based on property details.  
•	Neighbourhood data determines property valuation.  

•	Property value is calculated based on property details and neighbourhood data.   

•	Property details determines property value and neighbourhood data.   

