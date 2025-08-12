# Pune Metro Route Planner

Welcome to the Pune Metro Route Planner! This Java program helps you find the shortest route and total fare between two stations on Pune’s Purple and Aqua metro lines. It also supports easy line transfers at the Civil Court station.


## Features

- Lists all stations on the **Purple Line** (PCMC → Swargate) and **Aqua Line** (Vanaz → Ramwadi).
- Allows you to select a source and destination station by number.
- Calculates the shortest travel route using Dijkstra’s algorithm.
- Shows the total fare for the trip.
- Indicates if you need to change lines at **Civil Court** station.
- Lets you search for multiple routes in one session.


## How to Use

1. Run the program.
2. You will see numbered lists of stations for both metro lines.
3. Enter the number corresponding to your starting station.
4. Enter the number corresponding to your destination station.
5. View the suggested route, total fare, and interchange instructions if applicable.
6. Choose to search again or exit the program.

---

## How It Works

The program represents the metro network as a graph where stations are nodes connected by edges weighted with distances and fares. It uses **Dijkstra’s algorithm** to find the shortest path between stations. The **Civil Court** station is set as an interchange allowing free transfers between lines.

## Future Improvements

- Add a graphical user interface (GUI) for better usability.
- Expand to include more Pune Metro lines as they become operational.
- Incorporate train schedules and real-time updates.
- Implement fare discounts, passes, or multi-ride options.

## Project Structure

- `MetroGraph.java` — Handles the metro network graph and pathfinding logic.
- `Main.java` — Contains user interaction and manages the metro lines and fares.


Thank you for checking out the Pune Metro Route Planner! Feel free to explore, contribute, or suggest improvements.
