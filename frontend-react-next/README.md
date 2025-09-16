# Local Art Gallery Catalog

![Art Gallery Image](https://images.unsplash.com/photo-1565799515768-2dcfd834625c?q=80&w=3619&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D)

This is a toy project, a simple catalog for an art gallery exhibition. Most of the code is already written, however there are places where we'd like to extend the functionality of the catalog. This is an opportunity to show your skills and walk us through your thought process.

## Codebase

- This is a simple React.js (Next.js) frontend application that shows a list of artworks featured at the exhibition.
- There is also a form that allows users to bid on artworks in the catalog.

## Process

- Your interviewer will share the codebase with you. You will be asked one or two questions.
- You will have 15 minutes total so don't worry if you don't finish everything. We are more interested in your thought process and how you approach the problem.
- You can ask questions at any time.
- You can use any resources you want, including the internet, documentation and even AI/LLMs but be prepared to explain your reasoning.

## Questions

### Question 1: Adding searchability to the catalog (Ask Level: Beginner)

Take a look at the `artworkCatalog.tsx` file in the `src/components` folder. The `ArtworkCatalog` component is used to display a list of featured artworks at the exhibition. The artworks displayed are fetched from an external API. We want to make our catalog searchable, so that we can type in the artwork's name and see matching results. Specifically, if we type in the name of an artwork, we should see only the artworks whose name contains the search query.


Additionally, if there are no results matching the search query, the component should display "No artworks found".
Update the code below to handle the above requirements. 

### Question 2: Handling artwork bid form (Ask level: Intermediate)

The gallery wants to allow users to make bids on artwork. Therefore, the catalog needs to also have a form to submit a bid with the artwork name, artist and bid amount. We've included the layout for the form here, but we need to make this form functional. That is, when the user places a bid with the bid amount, artwork name and artist fields, they should receive a response from the 'submit' endpoint saying 'bid placed sucessfully'. If there is an error with the bid request, the user should be shown a message saying 'error placing bid, please try again shortly'. 

Assumptions:

- You can add any artwork name in the 'name' field 
- You can add any artist in the 'artist' field
- You can add any bid amount in the bid amount field 

Update the code to make it able to handle the above requirements. You can add, modify or remove any code you want.

### Question 3: Improving UI - Displaying maximum bid (Ask level: Intermediate)

Suppose we have a GET endpoint '/api/maxbid' that returns the maximum bid placed so far on the gallery. Display the maximum bid placed so far and whether the bid you want to place is larger than the maximum bid.