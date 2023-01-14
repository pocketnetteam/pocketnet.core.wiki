Decentralized system for finding barter candidates on Pocketnet blockchain
Steps in the process:
1. Save Search/Accepted
Top categories: Goods/ Services/ Money (Crypto/Metals/Fiat)
_*****What I want (list of things): FAVORITE CATEGORIES/Saved Search*****

2. Create ad
- select type of offer (fast search, long list of categories organized as a tree, Top categories: Goods/ Services/ Money (Crypto/Metals/Fiat), show 10 most popular. For example, Milk, Silver, Potatoes, Haircut, Manual Work, Tractor Work, Rye)
- Add photos/video + description, headline
- Add types of accepted barter alternatives (in order of preference) IF IT IS DOES NOT EXIST ALREADY
- Add approximate value per quantity (in local fx or PKOIN, but displayed in PKOIN) *DEFAULT*
- Add location (optional and granularity is optional, type ahead location)


3. Right after Offer Ad is created, take user to Best Fit feed:
- Show 2 and 3 way options sorted by the best match to preference and cumulative rating 
- Each option shows graphically the (triangle) with reputation of users, location and approximate equivalent exchange
- If user selects, two or three way chat is opened (four optional)
- Show map (if locations are available for all parties)

4. Add a button in chat Barter Completed or Leave Review
- Leave review with stars and textual for each ad
- Profile shows all reviews and comments

5. Profile page
- Similar to Bastyon
- Ratings and reviews of seller a la Ebay (aggregated from individual ads)
- Ability for author to archive ads
- Ability to pin ad

TECHNICAL DETAILS
What is required on the node:
- What user accepts, list of categories with ability to edit
- Barteron transactions (Profile rating/reviews will be aggregated from all ads, including archived ones)
-Smart search (INPUT: ad includes offer/accept  OUTPUT: ads that match on 2 or 3 way match)
- Notification for user that a 2 or 3 way match is found


What is required on the front:
- Add fast search of categories (neural network from Daniel)
- Create list of accepted categories using search Transaction
- Create Ad Transaction
- Show 2 or 3 way match in a diagram
- Launch 2 or 3 way chat group