# Project Zynla
## Background
Based on research [1], one primary design problem of search engines is its solitary nature. Searches take the form of an isolated interaction among the user and the search engine. Due to this drawback, search engines overlook the experience of users, which is useful for offering a more accurate result list in comparison to the others with similar preferences. The second inherent problem is one-size-fits-all, which means that irrespective of having different preferences, several users get the same results when they use the same query.

## Objective
To create a platform to search the Web collaboratively and provide relevant search results through semantic search.
## Goal

* Minimize search time to find relevant documents
* Easily find relevant document with zero or minimal search expertise
* Take advantage of search preferences of domain experts
* Take advantage of diverse experience and expertise levels of community members on a subject matter
* Take advantage of similarity and repetition of queries of search communities as a source of recommendations
* Take advantage of semantic search capabilities

## Use Cases

* Health/medicine: We needed to find information about iron deficiency and hypokalemia
* Academic projects: We are looking for reference footage and images for a High School project
* Travel: We are planning a trip to Alaska and all the details that go into it for a group of 10 of us”
* Shopping: We are looking for a used car
* Entertainment: We are searching for music on YouTube and lyrics
* Home/family: We are searching for a line of descent traced continuously from an ancestor (genealogy)
* Finance: We are researching different kinds of e-portfolios
* Hotels/Restaurants: We are searching for local hotels and restaurants
* Social events: We are planning a wedding
* Technology: We are looking for printer parts for our business operation

## Features

An end-user should be able to:

* Create teams through invites to perform search. Examples of teams can be Office-Colleagues, Family-Members, Friends, and Product-Developers.
* Create one or more Search Pockets, aka Domains. A Search Pocket is analogous to a folder that will hold related search information. Examples of Search Pockets can be, Demonetization, Mughal Empire, Mahabharata, India Vacation Ideas, and Cancer.
* Perform search and add a search result to a pocket. Search Pockets can be private (Only owner can view and contribute), team (team members can view and contribute), or public (Everybody can view and contribute).
* Edit, delete, and update stored search results.
* Collaborate with online team members during search in form of chats and Instant Messaging.
* Blog, add links, and other resources in a pocket to arrive at the final objective of the search.

The system for a search made by a user, should prioritize search results as:

1. Documents matching the search (if) present in the team pocket.
2. Documents matching the search (if) present in public pockets.
3. Documents returned by the semantic search engine.
4. Documents returned by the Search Provider (Google, Bing, Yahoo)

## Architecture

### Frontend 
User Interface to search collaboratively, manage pockets and teams.

The Search Result UI Prototype in Figure 1 show the results returned by Zynla for a Search.

[[images/ui_search_result_prototype.PNG]]

Figure 1: Search Result UI Prototype  
As shown in the UI prototype above, results are sorted by priority as:
* Results of team pocket 
* Results of public pockets 
* Results of semantic search 
* Results of public search engine
Also, in the UI prototype above:
* User can click **Mark Irrelevant** to hide a result from appearing further in the team search
* User can click **Add** to add the search result in a new Domain or to an existing one.

The Add New Domain/Statement UI Prototype is shown in Figure 2.

[[images/add_domain_statement_prototype.PNG]]

As shown in the UI prototype above, a user can:
* Save a search result to an existing domain or in a new domain.
* Add a statement describing the search results. User can use hashtags in a statement or a keyword-generator module will internally extract the relevant keywords (Read concepts)
* Specify context in which the search result will be saved.
* Set weightage for the statement with respect to the domain (Objective of the search).
* Optionally set additional properties to entities (Need to close on entities, relationships to which additional properties can be added). 

The Pockets UI Prototype is shown in Figure 3.
[[images/pocket_ui__prototype.PNG]]

As shown in the UI prototype above:
* User can tab through the existing pockets and view saved results.
* For a pocket, user can add links/resources and write blogs to drive the search objective of the pocket to a conclusion.
* User can like or dislike a result
* User can add comments to the result
* User can edit a result
* User can move a result to another pocket
* User (with appropriate permission) can delete a result 

### Backend Servers
1. Express Server with routes. 
2. Search service a NodeJS instances, running on Docker. This core service interacts with the three search sources: Graph (Neo4J), Semantic, and Search Provider for a search job.
3. User service a NodeJS instances, running on Docker. This service handles user authentication, role-based access-control, and team management of the application using external authentication APIs and local MongoDB instance.
3. Pocket service a NodeJS instances, running on Docker. This service manages search pockets stored in .
 
### Backend Data Stores
**Rediss**
* Activities 
* Likes and dislikes
* User subscriptions
* Results marked irreverent by users

**Neo4J**

Collaborative Search Concept Ontology

**MongoDB** 

Team, Search Term

### Communication
Communication is essential for the success of collaborative search. Since mainstream web browsers and search engines don’t incorporate communication tools, Zynla incorporates Team Chat and Instant messaging as the communication channels during a collaborative search. 

### External API (Under Consideration)

The proposed external APIs to be used by Zynla are:

* Invite Service: Invite through Facebook, Google+, Twitter, LinkedIn
* Authentication Service: OAuth2, Single Sign On. Facebook, Google 
* Search: Google, Bing, Yahoo
* Semantic Search: Oxygen (Under development in StackRoute)

The following figure shows the high-level architecture of Zynla.

[[images/highlevel_architecture.PNG]]


## References

[1] (Resnick and Varian, 1997; Balabanovic and Sho-ham, 1997; Schafer et al., 1999; Jameson and Smyth, 2007; Smyth, 2007; Morris, 2008).