## Black Box Testing Table

The following table represents Black Box Testing scenarios for the Playlist Application.

| Test Case ID | Test Scenario | Test Steps | Input Data | Expected Output | Comments |
|------------------|------------------|---------------|--------------|----------------|-------------|
| 01 | Add a new song | 1. Run the program 2. Select option 1 (Add Song) 3. Enter song details | Title: `"Ignite"` Artist: `"Alan Walker"` Play Count: `371000000` | `"Song added successfully!"` | Tests if a song is successfully added to the playlist |
| 02 | Add a duplicate song | 1. Run the program 2. Select option 1 (Add Song) 3. Enter the same song details twice | Title: `"Iridescent"` Artist: `"Linkin Park"` Play Count: `132000000` | `"Song already exists!"` (if duplicates are not allowed) or song added (if allowed) | Checks how the system handles duplicate entries |
| 03 | Remove an existing song | 1. Run the program 2. Select option 2 (Remove Song) 3. Enter song title | Title: `"Iridescent"` | `"Song removed successfully!"` | Ensures that an existing song can be removed properly |
| 04 | Remove a non-existent song | 1. Run the program 2. Select option 2 (Remove Song) 3. Enter a title that does not exist | Title: `"Random Song"` | `"Song Removed, if exists."` | Checks if the system correctly handles removal of non-existent songs |
| 05 | Print all songs when playlist is empty | 1. Run the program 2. Select option 3 (Print All Songs) | None | `"No songs in the playlist."` | Ensures correct behaviour when printing an empty playlist |
| 06 | Print all songs when songs exist | 1. Run the program 2. Select option 3 (Print All Songs) | Songs already added | Displays a list of all stored songs | Verifies that all stored songs are correctly displayed |
| 07 | Print songs above a play count threshold (with valid results) | 1. Run the program 2. Select option 4 (Print Songs Above Play Count) 3. Enter threshold | Play Count: `100000000` | Only songs with play count > `100M` are displayed | Ensures the filter correctly displays only songs exceeding the given play count |
| 08 | Print songs above a high play count threshold (no results) | 1. Run the program 2. Select option 4 (Print Songs Above Play Count) 3. Enter threshold | Play Count: `999999999` | `"No songs found with play count greater than 2100000000"` | Tests system behaviour when no songs meet the filter criteria |
| 09 | Remove A Song and then add it back | 1. Run the program 2. Select option 2 (Removes Song) 3. Enter Song Name, 4. Print all song, 5. Select Option 1,. 6. Add song name, artist and plays. , 7. Print all songs | Song Removed and Added Successfully ` | `Songs Removed if they do exist.` | Verifies that the program handles multiple commands in one go.  |
| 10 | Exit the application | 1. Run the program 2. Select option 5 (Exit) | None | `"Goodbye!"` (Program terminates) | Confirms that the application exits correctly when prompted |

## Testing - Black Box Tests
Test 1 - Add a new song 
![Test 1 Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/Test%201%20Output.png)

Test 2 - Add a duplicate song
![Test 2 Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/Test%202%20Output.png)

Test 3 - Remove an Existing song
![Test 3 Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/Test%203%20Output.png)

Test 4 - Remove a non-existing song
![Test 4 Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/Test%204%20Output.png)

Test 5 - Print all songs when playlist is empty
![Test 5 Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/Tests%205%20Output.png)

Test 6 - Print all songs when songs exist
![Test 6 Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/Test%206%20Output.png)

Test 7 -  Print songs above a play count threshold (with valid results)
![Test 7 Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/Test%207%20Output.png)

Test 8 - Print songs above a high play count threshold (no results) 
![Test 8 Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/Test%208%20Output.png)

Test 9 - Remove A Song and then add it back
![Test 9 Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/Test%209%20Output%20Part%201.png)

Test 9 - Part 2
![Test 9 Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/Test%209%20Output%20Part%202.png)

Test 10 - Exit the application
![Test 10 Output](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/Test%2010%20Output.png)

## Unit Testing
PlaylistTest 
Test 1 - #testAddSong
![TestAddSong.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestAddSong.png)
![TestAddSongOutput.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestAddSong%20output.png)

Test 2 - #testPrintAllSongs
![TestPrintAllSong.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestPrintAllSong.png)
![TestAddSongOutput.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestPrintAllSongs%20Output.png)

Test 3 - #testRemoveSong
![TestRemoveSong.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestRemoveSong.png)
![TestRemoveSong Output.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestRemoveSong%20Output.png)

Test 4 - #testRemoveNonExistentSong
![TestRemoveNonExistentSong.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestRemoveNonExistentSong.png)
![TestRemoveNonExistentSong Output.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestRemoveNonExistentSong%20Output.png)


Test 5 - #testPrintSongsAbovePlayCount
![TestPrintSongsAbovePlayCount.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestPrintSongsAbovePlayCount.png)
![TestPrintSongsAbovePlayCount Output.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestPrintSongsAbovePlayCount%20Output.png)

SongTest 
Test 6 - #TestToString
![TestToString.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestToString.png)
![TestToString Ouput.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestToString%20Ouput.png)

Test 7 - #TestSongCreation
![TestSongCreation.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestSongCreation.png)
![TestSongCreation Output.png](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/TestSongCreation%20Output.png)




## Use-Case Diagram and Use-Case Descriptor 
![Use-Case Diagram](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/UML%20Case%20Diagram.png)

## UML Class Diagram - Plus Code
Code
![Code](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/UML%20Class%20Diagram%20-%20Code.png)

Class Diagram
![UML Class Diagram](https://github.com/BSc-Hons-Computing-Bolton-Uni/swe4305-portfolio-001-Luke213005/blob/main/Logbook/ProjectA/UML%20Class%20Diagram.png)

## Video
![Project A Video](https://www.youtube.com/watch?v=9UWDObQxDRw)