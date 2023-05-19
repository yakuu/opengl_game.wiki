/*****************************************
* OpenGL Scene Documentation            *
*****************************************/

// The "OpenGL Scene" project is a simple interactive scene implemented using OpenGL. It consists of a grid of cells, a cube, and a camera that can be controlled by the user. The scene is displayed in a window using the GLUT library.

// Code Structure
// --------------

// The code is organized into three header files (class.h, keyboard_mouse.h, and materials.h) and one main source file (main.cpp).

// - class.h: Contains the class definitions for Grid, Cube, and Camera. It also includes the Game class, which represents the game logic of the scene.

// - keyboard_mouse.h: Contains the mouse and keyboard input handling functions used by GLUT to interact with the scene.

// - materials.h: Defines the Materials class, which handles material properties for the objects in the scene.

// - main.cpp: Main source file that sets up the OpenGL context, initializes the objects, and defines the display and idle functions.

// Usage
// -----

// To run the OpenGL scene, compile and run the main.cpp file with the necessary OpenGL and GLUT dependencies. The scene will open in a window, and you can interact with it using the keyboard and mouse.

// Objects and Classes
// -------------------

// The scene consists of the following objects and classes:

// 1. Grid: Represents a grid of cells in the scene. It has properties like the number of rows and columns, cell size, and scale. The draw function is responsible for rendering the grid using OpenGL's GL_QUADS.

// 2. Cube: Represents a cube object in the scene. It has properties like the position (x and y) and a reference to the Grid object it belongs to. The draw function is responsible for rendering the cube using OpenGL's GL_QUADS.

// 3. Camera: Represents a camera object in the scene. It has properties like the camera position (camPosX, camPosY, camPosZ), target position (targetX, targetY, targetZ), and rotation angles (angleX, angleY). The camera can be moved and rotated using keyboard inputs. The applyTransformations function applies the camera transformations using gluLookAt.

// 4. Game: Handles the game logic of the scene. It contains a reference to the Grid object and a Cube object. The keyboard function handles keyboard inputs and updates the position of the cube accordingly.

// Interaction
// -----------

// The scene supports the following interactions:

// - Mouse: Clicking the left mouse button at a specific position on the window sets the camera's target position to that point in the world coordinates.

// - Keyboard: The following keyboard inputs are supported:
//   - 'w': Moves the cube upward in the grid.
//   - 's': Moves the cube downward in the grid.
//   - 'a': Moves the cube to the left in the grid.
//   - 'd': Moves the cube to the right in the grid.
//   - '8': Moves the camera forward.
//   - '2': Moves the camera backward.
//   - '4': Moves the camera left.
//   - '6': Moves the camera right.
//   - '7': Moves the camera up.
//   - '9': Moves the camera down.
//   - '1': Rotates the camera around the X-axis in a positive direction.
//   - '3': Rotates the camera around the X-axis in a negative direction.
//   - '+': Rotates the camera around the Y-axis in a positive direction.
//   - '-': Rotates the camera around the Y-axis in a negative direction.

// Highlights
// ----------

// Here are some notable highlights of the code:

// - The Grid class demonstrates how to render a grid of cells using OpenGL's GL_QUADS. It uses the Materials class to apply material properties to its cells. It shows how to use OpenGL's glColor3f function to set the color of different cells.

// - The Camera class provides a basic camera implementation, allowing the user to move and rotate the camera within the scene. The gluLookAt function is used to apply the camera transformations.

// - The Game class demonstrates how to handle keyboard inputs and update the position of the cube based on user input.

// - The display function is responsible for rendering the grid and the cube. It is called repeatedly to update the scene.

// Conclusion
// ----------

// The "OpenGL Scene" project provides a starting point for creating interactive scenes using OpenGL. It demonstrates how to create and render objects, handle user input, and implement basic camera functionality. Feel free to modify and expand upon the code to create more complex scenes and interactions.
