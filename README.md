# Multimedia Collection Manager

A Python tool that sorts folders of images, video, HTML and JSON into MongoDB, then shows each image next to its matching JSON record in a desktop gallery.

## What it does

- **Sorts files by type.** Each subfolder becomes its own MongoDB database, with separate collections for images, video, HTML and JSON.
- **Handles large files.** Video and audio files over about 16 MB, MongoDB's document limit, go into GridFS.
- **Matches images to their data.** It searches nested JSON for the record that refers to each image.
- **Shows the results.** Two Tkinter viewers display the images with their ID, type, date, sender and text.

## Files

| File | What it does |
|---|---|
| `Sorting_Code/sortCode.py` | Reads the folders and loads the files into MongoDB |
| `JSON_Mapping/JSONMappingCode.py` | Finds the JSON record for one image and prints it |
| `GUI/gui.py` | Shows images beside their JSON, 10 per page |
| `GUI/galleryViewGUI.py` | Shows thumbnails, and opens an image with its data when you select it |

## Run it

You need Python 3 and MongoDB running locally on port 27017. Tkinter comes with most Python installs.

1. Install the packages:

   ```
   pip install pymongo pillow
   ```

2. In `Sorting_Code/sortCode.py`, set `collection_directory` to your main folder. Put each collection in its own subfolder, for example:

   ```
   my_files/
     my_collection/
       photo_1.jpg
       result.json
   ```

3. Load the files:

   ```
   python Sorting_Code/sortCode.py
   ```

4. In `GUI/gui.py`, change `NewJsonTesting` to the name of your subfolder, then open the viewer:

   ```
   python GUI/gui.py
   ```

   The same setting is in `GUI/galleryViewGUI.py`.

## JSON format

An image is matched when a JSON record has a `photo` value of `photos/<file name>`, or a `thumbnail` value of `video_files/<file name>`. The viewers read one JSON file per database.

## Current limits

- Audio files under about 16 MB can't be saved yet.
- The thumbnail viewer can't open an image that has no matching JSON record.
- Paths and database names are set in the code.

## Tools

Python, MongoDB, GridFS, PyMongo, Tkinter, Pillow
