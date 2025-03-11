Black Box Testing - 
## Black Box Testing Table

The following table represents **Black Box Testing** scenarios for the **Playlist Application**.

| **Test Case ID** | **Test Scenario** | **Test Steps** | **Input Data** | **Expected Output** |
|------------------|------------------|---------------|--------------|----------------|
| **BB01** | Add a new song | 1. Run the program 2. Select option **1** (Add Song) 3. Enter song details | Title: `"Popular Monster"` Artist: `"Falling In Reverse"` Play Count: `418000000` | `"Song added successfully!"` |
| **BB02** | Add a duplicate song | 1. Run the program 2. Select option **1** (Add Song) 3. Enter the same song details twice | Title: `"Popular Monster"` Artist: `"Falling In Reverse"` Play Count: `418000000` | `"Song already exists!"` (if duplicates are not allowed) or song added (if allowed) |
| **BB03** | Remove an existing song | 1. Run the program 2. Select option **2** (Remove Song) 3. Enter song title | Title: `"Circles"` | `"Song removed successfully!"` |
| **BB04** | Remove a non-existent song | 1. Run the program 2. Select option **2** (Remove Song) 3. Enter a title that does not exist | Title: `"Random Song"` | `"Song not found. No changes made."` |
| **BB05** | Print all songs when playlist is empty | 1. Run the program 2. Select option **3** (Print All Songs) | None | `"No songs in the playlist."` |
| **BB06** | Print all songs when songs exist | 1. Run the program 2. Select option **3** (Print All Songs) | Songs already added | Displays a list of all stored songs |
| **BB07** | Print songs above a play count threshold (with valid results) | 1. Run the program 2. Select option **4** (Print Songs Above Play Count) 3. Enter threshold | Play Count: `100000000` | Only songs with play count > `100M` are displayed |
| **BB08** | Print songs above a high play count threshold (no results) | 1. Run the program 2. Select option **4** (Print Songs Above Play Count) 3. Enter threshold | Play Count: `999999999` | `"No songs found with play count greater than 999999999"` |
| **BB09** | Invalid input for play count | 1. Run the program 2. Select option **4** (Print Songs Above Play Count) 3. Enter non-numeric input | Play Count: `"abc"` | `"Invalid input! Please enter a number."` |
| **BB10** | Exit the application | 1. Run the program 2. Select option **5** (Exit) | None | `"Goodbye!"` (Program terminates) |


## Black Box Testing Table

The following table represents **Black Box Testing** scenarios for the **Playlist Application**.

| **Test Case ID** | **Test Scenario** | **Test Steps** | **Input Data** | **Expected Output** | **Comments** |
|------------------|------------------|---------------|--------------|----------------|-------------|
| **BB01** | Add a new song | 1. Run the program 2. Select option **1** (Add Song) 3. Enter song details | Title: `"Sunflower"` Artist: `"Post Malone"` Play Count: `50000000` | `"Song added successfully!"` | Tests if a song is successfully added to the playlist |
| **BB02** | Add a duplicate song | 1. Run the program 2. Select option **1** (Add Song) 3. Enter the same song details twice | Title: `"Sunflower"` Artist: `"Post Malone"` Play Count: `50000000` | `"Song already exists!"` (if duplicates are not allowed) or song added (if allowed) | Checks how the system handles duplicate entries |
| **BB03** | Remove an existing song | 1. Run the program 2. Select option **2** (Remove Song) 3. Enter song title | Title: `"Shape of You"` | `"Song removed successfully!"` | Ensures that an existing song can be removed properly |
| **BB04** | Remove a non-existent song | 1. Run the program 2. Select option **2** (Remove Song) 3. Enter a title that does not exist | Title: `"Random Song"` | `"Song not found. No changes made."` | Checks if the system correctly handles removal of non-existent songs |
| **BB05** | Print all songs when playlist is empty | 1. Run the program 2. Select option **3** (Print All Songs) | None | `"No songs in the playlist."` | Ensures correct behavior when printing an empty playlist |
| **BB06** | Print all songs when songs exist | 1. Run the program 2. Select option **3** (Print All Songs) | Songs already added | Displays a list of all stored songs | Verifies that all stored songs are correctly displayed |
| **BB07** | Print songs above a play count threshold (with valid results) | 1. Run the program 2. Select option **4** (Print Songs Above Play Count) 3. Enter threshold | Play Count: `100000000` | Only songs with play count > `100M` are displayed | Ensures the filter correctly displays only songs exceeding the given play count |
| **BB08** | Print songs above a high play count threshold (no results) | 1. Run the program 2. Select option **4** (Print Songs Above Play Count) 3. Enter threshold | Play Count: `999999999` | `"No songs found with play count greater than 999999999"` | Tests system behavior when no songs meet the filter criteria |
| **BB09** | Invalid input for play count | 1. Run the program 2. Select option **4** (Print Songs Above Play Count) 3. Enter non-numeric input | Play Count: `"abc"` | `"Invalid input! Please enter a number."` | Verifies that the program handles invalid input gracefully |
| **BB10** | Exit the application | 1. Run the program 2. Select option **5** (Exit) | None | `"Goodbye!"` (Program terminates) | Confirms that the application exits correctly when prompted |