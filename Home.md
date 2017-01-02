# Zynla
## Background and Motivation

The magnitude of Web searches made by Internet users every day along with a rapidly expanding collection of heterogeneous documents without any moderation present challenges that all modern search engines continue to struggle with. 

Based on research [1], the primary challenge of all modern Search engines is its solitary nature. Searches take the form of an isolated interaction among the user and the search engine. Due to this drawback, Search engines overlook the experience of users, which is useful for offering a more accurate result list in comparison to the others with similar preferences. The second inherent problem is one-size-fits-all, which means that irrespective of having different preferences, several users get the same results when they use the same query.

Vague queries, impatient, and inexperience users are also some major challenges that search engines face.

This project, code named Zynla is an attempt to address the need of a more natural and methodical search solution. Zynla analyzes search behavior of communities of like-minded users to provide relevant search results based on community preferences. 

Zynla is based on the idea that appeared in the Technical Paper "[Applications and Innovations in Intelligent Systems XXI](http://www.amazon.in/Research-Development-Intelligent-Systems-Incorporating/dp/3319026208)" 

"_Collaborative search is motivated by two key ideas. First, specialized search engines attract communities of users with similar information needs and so serve as a useful way to limit variations in search context. For example, a search field_
_on an Car Web site is likely to attract queries with a car-related theme, and queries such as `jaguar' are more likely to relate to fast cars than to a wild elements. Second, by monitoring user selections for a query_
_it is possible to build a model of query-page relevance based on the probability that a given page pj will be selected by a user when returned as a result for query qi._"

Zynla combines both of these ideas in the form of a collaborative search platform that analyses the patterns of queries, results, and user selections from a given search interface.

## Objective
To create a platform to search the Web collaboratively. 

To provide relevant search results through collaborative activities combined with semantic search.
## Goal
The goal of Zynla are:

* Minimize search time and effort to find relevant documents
* Easily find relevant document with zero or minimal search expertise
* Take advantage of search preferences of domain experts
* Take advantage of diverse experience and expertise levels of community members on a subject matter
* Take advantage of similarity and repetition of queries of search communities as a source of recommendations
* Take advantage of semantic search capabilities

## Use Cases
Some use cases for application of Zynla as a search solution are:
* **Health/medicine**: We needed to find information about iron deficiency and hypokalemia
* **Academic projects**: We are looking for reference footage and images for a High School project
* **Travel**: We are planning a trip to Alaska and all the details that go into it for a group of 10 of us”
* **Shopping**: We are looking for a used car
* **Entertainment**: We are searching for music on YouTube and lyrics
* **Home/family**: We are searching for a line of descent traced continuously from an ancestor (genealogy)
* **Finance**: We are researching different kinds of e-portfolios
* **Hotels/Restaurants**: We are searching for local hotels and restaurants
* **Social events**: We are planning a wedding
* **Technology**: We are looking for printer parts for our business operation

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

## High Level Architecture

### Frontend 
User Interface to search collaboratively, manage pockets and teams.

The Search Result UI Prototype in Figure 1 show the results returned by Zynla for a Search.

[[images/ui_search_result_prototype.PNG]]

Figure 1: Search Result UI Prototype  
As shown in the UI prototype above, results are sorted by priority in descending order as:
* Results of team pocket 
* Results of public pockets 
* Results of semantic search 
* Results of public search engine
Also, in the UI prototype above:

User can click **Mark Irrelevant** to hide a result from appearing further in the team search
User can click **Add** to add the search result in a new Domain or to an existing one.

The Add New Domain/Statement UI Prototype is shown in Figure 2.

[[images/add_domain_statement_prototype.PNG]]

As shown in the UI prototype above, a user can:
* Save a search result to an existing pocket or in a new pocket.
* Add a statement describing the search results. User can use hashtags in a statement or a keyword-generator module will internally extract the relevant keywords (Read concepts)
* Specify context in which the search result will be saved.
* Set weightage for the statement with respect to the objective of the search.
* Optionally set additional properties to entities (Need to close on entities, relationships to which additional properties can be added). 

The Pockets UI Prototype is shown in Figure 3.
[[images/pocket_ui__prototype.PNG]]

As shown in the UI prototype above, a user can:
* Navigate between the existing pockets and view saved results.
* Add links/resources and write blogs to drive the search objective of the pocket to a conclusion.
* Like or dislike a result
* Add comments to the result
* Edit a result
* Move a result to another pocket
* Delete a result (with appropriate permission set) 

### Backend Servers
1. Express Server with routes and middleware functions. 
2. Search Manager a NodeJS instances, running on Docker. Search Manager interacts with three services for a Search job: Zynla pocket crawler, Symantic searcher, and Web searcher. Search manager is also responsible for ranking results
3. Zynla pocket searcher: A NodeJS instance, running on Docker that uses Neo4J  
4. Semantic searcher: A NodeJS instances, running on Docker that uses semantic search engine 
4. Web searcher: A NodeJS instances, running on Docker that uses public search engine  
 
### Backend Data Stores
**Rediss**
* User Activities 
* Likes and dislikes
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

## Collaborative Search Concept Ontology
###The Building Blocks - Entities

* Search starts with a domain. 
* Statements makes up a domain.
* Concepts appear within statements.
* Statement appear within a context. Context act as glue between concept and statement.
* The concepts, the statements, and the contexts are all made by users.

Based on the preceding listing, entities are modeled as: Domain, Statement, Concept, Context, and User

###The Binders - Relationships

* A DOMAIN is **comprised** of STATEMENTS
* A STATEMENT is made **in** a CONTEXT
* A CONCEPT occurs **at** a CONTEXT
* CONCEPTS connected **to** other CONCEPTS are part **of** a STATEMENT
* STATEMENT, CONTEXT, and CONCEPT are made **by** USER

The bold keywords in the preceding listing are the relationships between the entities.

Figure 4 shows the graph generated by a first save on a domain.

[[images/First_Graph.PNG]]

Figure 5 shows the graph generated for multiple users, statements, and contexts.

[[images/Second_Multiple_Entities_Graph.PNG]]

Figure 5 shows the graph in Neo4J.
[[images/Neo4J_Initial_Graph.PNG]]
## References

1. (Resnick and Varian, 1997; Balabanovic and Sho-ham, 1997; Schafer et al., 1999; Jameson and Smyth, 2007; Smyth, 2007; Morris, 2008).