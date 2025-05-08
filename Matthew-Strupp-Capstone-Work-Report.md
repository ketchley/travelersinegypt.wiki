**Project Work Narrative**

The purpose of my work on the Travelers in Egypt project was to create a sustainable metadata format for the project’s items by merging the multiple CSV files derived from the project’s former SQL database into a single CSV template formatted for use in the CollectionBuilder platform. Beyond this key goal, my work also involved refining the metadata structure and CollectionBuilder search and browse templates to allow filtering and searching by the appropriate fields as well as using the Internet Archive IDs provided in the metadata to draw thumbnail images and a viewable version of the whole book in IIIF format into the collection. I also carried out minor design work on the project site, such as adding the project logos.

My work was carried out in three stages. First came an education stage where I familiarized myself with the project, read and followed the walkthroughs in the CollectionBuilder documentation to understand how it functions, and met with the Center for Digital Inquiry and Learning (CDIL) team at the University of Idaho Library, who developed CollectionBuilder, to get their input on how to meet the project requirements. Second came a planning stage, where I worked with the CDIL team to determine the feasibility of the project and develop a solution to meet the project requirements. Third came the implementation stage where I carried out the database conversion and adapted the CollectionBuilder data templates to fit the needs of the project.

The merging of the CSV databases was accomplished by assigning each “traveler” an id and associating this with the publication id, so that publications associated with the same traveler are also associated with the information linked to that traveler. The formatting of the metadata was done following the instructions in the CollectionBuilder documentation and the config-metadata, config-browse, and config-search files were modified to fit the structure and requirements of the project data. Filtering buttons were enabled for the Traveler, Nationality, Gender, and Publisher fields to assist in narrowing browsing to items possessing a particular value in one of these fields.

To draw thumbnails and whole books from the Internet Archive API, I worked with the CDIL team at the University of Idaho to use Open Refine to programmatically identify the necessary links in each item’s IIF manifest based on the Internet Archive IDs already present in the metadata CSVs. I also worked with the CDIL team to add an embed for the Internet Archive’s book viewer so that the whole book can be viewed in item records for which an Internet Archive scan of the book is available. 

On the design side, project logos were uploaded to project sponsor Sarah Ketchley’s faculty cloud space and linked in the appropriate configuration fields.

**Future Enhancements**

There are a number of future enhancements that can be carried out to improve and expand the Travelers in Egypt project. Here are some that myself and Sarah Ketchley identified in the course of my work on the project:
* A number of items currently have a Google Books notice for their thumbnail rather than the book cover because this is the first image in the IIF manifest. The metadata includes links to a second or third page, which could be slotted in to the thumbnail field, but it would be most efficient to automate the process and use OCR to identify which books require this modification.
* This project could make use of CollectionBuilder’s mapping future to provide an interactive map of places mentioned in the books included in the collection. This could be done using machine reading software to identify the place names mentioned in each text and then using this list of locations to populate the map.
* For records which don’t currently have Internet Archive scans, a placeholder thumbnail could be created which draws on the aesthetic sensibility of the late 19th and early 20th century book covers that are featured in the items for which scans are available. If these books can be located, they could also be scanned and added to Internet Archive and then their IIIF manifests could be used in the project in the same manner as the other items
* A more extensive redesign of the site should be carried out to make use of the theme colors, meet accessibility standards, and make use of featured images. 
* An about page describing the collection should be added.

**Instructions for Updating Content**

One of the major goals of this project was to create a digital collection that is sustainable and can be easily updated without extensive technical knowledge. These are instructions for adding new items to the collection using the metadata csv:

1. Download the travelers-metadata csv from the repository and open it in google sheets.
2. Assign an object ID in column A following the construction travelersXYZ, with XYZ being the next number after the item currently at the bottom of the list. There are 456 items in the collection at this time, so the next item would have the ID travelers457.
3. In columns B-D provide the traveller/author’s name, nationality, and gender if known. Names should be formatted as Firstname, Lastname.
4. Determine whether or not the traveler is already on the list. If so, use the same traveler id for them as already assigned in column E. If not, assign a new traveler ID sequentially following the highest value currently in use. For example the highest traveler ID value is currently 409, so the next one would be 410.
5. Assign a publication ID in column F using the same procedure.
6. Add the publication title to column G
7. In column H, provide the estimated years of travel for the traveler. Column I is used to generate the timeline for the site. Its value must be a standard four digit number and should match the beginning of travel date as closely as possible. In case of ambiguity, default to the earliest year of the decade of travel.
8. In columns J-I, provide the name of the publisher, the place of publication, and the date of publication.
9. Use column M to provide any miscellaneous notes about the publication and column N to provide a summary of the work.
10. In columns O and P, provide the start and end dates of travel.
11. Column Q is for the item’s Internet Archive identifier, if it has one. Column R provides the link to the item’s Internet Archive page. This url follows the format: https://archive.org/details/ [ia_ident]
12. Column S is used for notes related to the item’s Internet Archive representation.
13. Column T is used for the display template. For items with an Internet Archive page, use ia_embed. For those without one, use record.
14. Column U should contain the same link as column Q.
15. Column V links to the item’s IIIF manifest. It follows the recipe: https://iiif.archive.org/iiif/3/ [ia_ident] /manifest.json
16. Columns W and X link to the image_small and image_thumb derived from the IIF manifest. Here are the recipes for these columns.

W: https://iiif.archive.org/image/iiif/3/ [ia_ident] J%2F [ia_ident] _jp2.zip%2F [ia_ident] _jp2%2F [ia_ident] _0000.jp2/full/,800/0/default.jpg

X: https://iiif.archive.org/image/iiif/3/ [ia_ident] J%2F [ia_ident] _jp2.zip%2F [ia_ident] _jp2%2F [ia_ident] _0000.jp2/full/,450/0/default.jpg

17. Columns Y and Z provide an alternative second and third page to use as a thumbnail or image_small if the first page isn’t the actual book cover. Here are the recipes for these columns:

Y: https://iiif.archive.org/image/iiif/3/ [ia_ident] %2F [ia_ident] _jp2.zip%2F [ia_ident] _jp2%2F [ia_ident] _0002.jp2/full/,450/0/default.jpg

Z: https://iiif.archive.org/image/iiif/3/ [ia_ident] %2F [ia_ident] _jp2.zip%2F [ia_ident] _jp2%2F [ia_ident] _0001.jp2/full/,450/0/default.jpg

18. Now you’ve filled out all the metadata fields. Plug the travelers-metadata csv back into the repository and double check that your new item is displaying the way you want it to!
