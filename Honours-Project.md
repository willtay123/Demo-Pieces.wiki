This will be host for the plans of my Honour Stage Project at Hull University.
  
## Goal:
  
To create a Component-Based Game Engine that makes use of the messenger approach
  
## Language:
  
C++
  
## APIs and Libraries
  
* OpenGL
* GLFW
* GLAD
* GLM
* SOIL
  
  
# Project Contents:
  
## Managers:
  
* Entity - Manages the entities
* Component - Gives components a run-time identifier based on their type
* Scene - Manages the scenes and their update and render methods
* Render - Responsible for drawing to the screen
* Resource - Memory manages assets to prevent duplicate memory
  
## Objects:
  
* Entity
* Camera
* Texture - Holds the texture ID and any additional information (width, height, ...)
* Geometry - Holds model data (vertices, normals, uvs, indices, ...)
  
## Interfaces:
  
* IComponent
* ISystem
* IScene
* IMessage