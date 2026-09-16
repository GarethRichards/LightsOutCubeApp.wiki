# Project Goal
The LightsOutCubeApp repository contains a functional emulator and solver for the Tiger Electronics Lights Out Cube (late 1990s) . The current focus is on solving puzzles and rendering a 3D XAML interface.

To create a fully realistic version, we need to move beyond solving logic and replicate the physical experience of the toy. This means capturing the tactile and sensory feedback—the specific sounds, the light behaviors on success, and the distinct failure states.

We need your help documenting the original hardware.

# What We Know (From the Manual)
The original Tiger Lights Out Cube (Model 7-592) manual provides a foundation for the game logic and some high-level feedback behaviors.

Known Feedback Mechanisms:

Sound: The cube has a "Sound" button to toggle audio on/off. Sounds are produced for button presses, invalid inputs (a "beep"), and likely during the startup sequence.

Success Display: Solving a puzzle in the minimum number of moves triggers a "blinking light show chasing around the entire display".

Failure Display: Solving a puzzle in more moves than the minimum but within an acceptable limit causes a number to flash on the display (indicating excess moves). Solving in more than 10 extra moves displays a lighted "X" and requires a retry.

## The Documentation Gap (How You Can Help)
The manual describes what happens, but not the exact character of the behavior. To make the app feel real, we need to capture the specific details that only the physical toy can provide.

We are looking for recordings or precise descriptions of:

### 1. Sound Recordings
Any original sound recordings welcome.

Startup Sequence: The manual mentions a "quick 'startup' sequence". Does this have a unique sound or chime?

Invalid Input/Error: The manual notes a "beep" for invalid puzzle inputs. What is the pitch and duration of this beep?

Success/Failure/Help: Are there distinct sounds for solving a puzzle, failing a puzzle, or using the Help button?

How to contribute sounds: Please open a new "Issue" or "Discussion" on the repository with the subject "Sound Recording: [Behavior Name]." Attach an audio file (WAV, MP3) or a detailed textual description (e.g., "short, high-pitched beep, ~0.2 seconds").

### 2. Success Display Behavior
The manual describes a "blinking light show chasing around the entire display" . We need to know exactly how this looks.

Pattern: Is it a single light moving in a line? A full row/column blinking on and off? Does it snake across faces?

Speed: How fast does it "chase"? Is it a steady rhythm or does it accelerate?

Duration: Does it loop indefinitely until you press a button, or is it a timed sequence?

Color: Are all lights the same color (typically red/orange LEDs on these toys), or is there variation? (Most Lights Out games use a single LED color per button).

How to contribute: Describe the sequence step-by-step. For example: "All lights flash on for 0.5s, then a single light travels along the top row of Face 1, then down the right column of Face 2..."

### 3. Failure Behavior
The manual states that exceeding the move limit results in a number flashing or a lighted "X" .

The "Excess Moves" Number: How does it display a number like "2"? Does it use a dedicated LED segment, or does it flash a specific button? How long does it flash?

The "X" Display: How is the "X" formed? Is it a pattern of lights, or a specific character on a display? Does it stay on until reset?

Sound on Failure: Is there a distinct "failure" sound that accompanies the "X" or the flashing number?

# Proposed Technical Plan
Once the behavioral data is collected, we can implement the realistic layer. You will need to press the on button to start the puzzle.

Audio Engine: Integrate a lightweight audio library to play the collected sound files. Tie them to the existing event handlers (OnButtonPress, OnSolve, OnError).

Animation System for Feedback: Extend the CubeViewModel to include states for "Solving," "Failed," and "DisplayingMoves." This will drive the XAML animations to replicate the documented success chase and failure flashes.

Puzzle State Validation: The existing solver is fast . We can use it to verify the minimum moves and trigger the appropriate success/failure states based on the player's move count.

Hardware Verification Mode: Implement a "Verification" feature where the app displays a known puzzle pattern, and an owner can confirm if it matches their physical toy, helping to correct any transcription errors mentioned in the readme .

# How to Contribute
You don't need to be a developer to help. If you own a Lights Out Cube, your observations are the missing piece.

Document: Post your descriptions of the sounds and lights in the GitHub Discussions.

Record: If possible, record the sounds on your phone and upload them.

Verify: Check the existing puzzle definitions in the code against your toy and report discrepancies.

This wiki is a living document. As we fill these gaps, we will update the "Known" section and move the "Documentation Gap" items into the development plan.
