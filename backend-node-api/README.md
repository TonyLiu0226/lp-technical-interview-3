# Local Art Gallery Online Service

![image](https://images.unsplash.com/photo-1565799515768-2dcfd834625c?q=80&w=3619&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D)

This is a toy project. This is a simple booking service for an art gallery exhibition. Most of the code is already written, however there are places where things could be done better or logic that is missing. This is an opportunity to show your skills and walk us through your thought process. We only care how you tackle things even if you don't know how to.

## Codebase

- This is a simple backend codebase disguised as a gallery's backend.
- To keep things simple, the application uses an in-memory database.
- The code is also written in JavaScript and you don't need to run the code.

## Process

- Your interviewer will share the codebase with you. You will be asked one or two questions.
- You will have 10-15 minutes total so don't worry if you don't finish everything. We are more interested in your thought process and how you approach the problem.
- You can ask questions at any time and we encourage you to think aloud and share your thoughts.
- You can use any resources you want, including the internet, documentation and even AI/LLMs but be prepared to explain your reasoning.

## Questions


### Question 1: Artwork Data Structure (Ask Level: Beginner)


Take a look at the `Artwork` file in the `models` folder. The `Artwork` class is used to represent a piece of art in the system. There is also a `Gallery` class inside (models folder) that is used to represent the gallery. The gallery keeps a list of all paintings it has in its collection.

The gallery wants to expand its collection to include other types of art, such as **furniture** and **photographs**; however, the current data structure is not flexible enough to handle this. Photographs have an extra attribute to keep the location of where it was taken. Furniture have a direction in degrees from north to know how to position them.

Walk us through the current data structure and then update the code to make it able to handle different types of art.

### Question 2: Storage and Display (Ask Level: Beginner and Intermediate and Advanced)


The gallery wants to monitor the weight of the pieces on display to help manage different venues. The gallery marks pieces of art as being displayed or in storage at any given time. The displayed pieces are hung on the walls of the venue, however, there is only so much weight that these walls can hold. 

What the gallery wants to be able to do is:

- Mark pieces of art as being displayed or in storage at any given time
- Calculate how much weight is taken up by all the pieces of art on the wall
- Prevent pieces of art from being displayed if it exceeds the weight limit

Go over the `Gallery` class first, you will mainly have to update `moveArtwork`. Update the code to make it able to handle the above requirements. You can add, modify or remove any code you want. You may need to add more properties or helper functions to the `Artwork` class(es).

Assumptions you can make:

- All art pieces should have a non-negative weight. They are either displayed or in storage.
- Do not worry about location, dimensions or any orientation of the art pieces; only the weight.
- The gallery has no storage limitation.
- Artwork titles are unique.

Tip 1: You might need to keep track of where each artwork is (storage or display)


### Question 3: API for artworks on display (Ask Level: Intermediate and Advanced)


The gallery will at one point want to make a website to show off their pieces of artwork. They want to be able to retrieve **ALL** artworks at the art gallery as well as find those **ONLY** display. Moreover, they want to be able to view a retrieve a single artwork based on its **name**.

Your task is to expose a REST API to deliver the above needs. Based on your work from Q2 you can use the Gallery functions and implement this API.

Tip 1: You will need to have two endpoints. One for getting artworks and the other for getting the single artwork

Tip 2: For getting artworks there should be a way for the endpoint to know if the request wants all artworks or only the ones on display.

Tip 3: Remember the titles are used as ID. Unfortunately that will mean the titles can have spaces in them.

---