_Unless noted otherwise, maintenance should be done from your own Youth Impact Google account, not from youthimpactautomation@gmail.com._

## Enable or disable automatic updates of the views

1. Open the facilitator_database_main file.
2. In the github sheet, set the value in the cell below “enabled” to 1 (enabled) or 0 (disabled).

## Rename a view group

1. Open the facilitator_database_main file.
2. In the group_id column of the groups sheet, replace the group’s current name with its new name.
3. In the first row of the show_columns sheet, replace the group’s current name with its new name.
4. In the first row of the hide_rows sheet, replace the group’s current name with its new name.
5. In the group_id column of the viewers sheet, replace every occurrence of the group’s current name with its new name.

## Add a view group

1. Open the facilitator_database_main file.
2. In the groups sheet, enter the group’s name in the group_id column on the first empty row.
3. Leave the value in the file_url column empty for now.
4. In the show_columns sheet, insert a column to the right of the right-most column.
5. In the first row of the new column, enter the group’s name.
6. In each of the other rows, enter a 0 or 1 indicating whether the group should see that column of the data (0 = no, 1 = yes).
7. In the hide_rows sheet, insert a column to the right of the right-most column.
8. In the first row of the new column, enter the group’s name.
9. In each of the other rows, enter “show” or “hide” (without quotes) indicating whether the group should see rows of the data for which the corresponding column_name has the corresponding column_value.
10. In the viewers sheet, enter the name and email address for each individual of the new group in the viewer_name and viewer_email columns, along with the group’s name in the group_id column.
11. Sign in to Google Drive as [youthimpactautomation@gmail.com](mailto:youthimpactautomation@gmail.com).
12. In the facilitator_database folder, create a blank spreadsheet.
13. Name the spreadsheet whatever you want. The name will be changed the next time the code runs.
14. Click on Share, add [googledrive@youth-impact-360318.iam.gserviceaccount.com](mailto:googledrive@youth-impact-360318.iam.gserviceaccount.com) as an editor, and click Send.
15. Copy the URL of the new spreadsheet.
16. Go back to the facilitator_database_main file, to the groups sheet, and paste the URL in the corresponding row in the file_url column.
17. Sign out of Google Drive.

## Remove a view group

1. Open the facilitator_database_main file.
2. In the groups sheet, delete the row corresponding to that group.
3. In the show_columns sheet, delete the column corresponding to that group.
4. In the hide_rows sheet, delete the column corresponding to that group.
5. In the viewers sheet, delete the rows corresponding to that group.
6. Sign into Google Drive as [youthimpactautomation@gmail.com](mailto:youthimpactautomation@gmail.com).
7. In the faciliator_database folder, delete the Google Sheet corresponding to that group.
8. Sign out of Google Drive.

## Change which columns in the data are visible to which groups

1. Open the facilitator_database_main file.
2. In the show_columns sheet, change the relevant value(s) from 0 to 1 or 1 to 0.

## Change which rows in the data are hidden from which groups

1. Open the facilitator_database_main file.
2. In the hide_rows sheet, add or remove rows or modify values as desired.
    1. By default, all rows of the dataset are visible to all groups.
    2. To hide rows in the dataset from one or more groups, specify the appropriate column_name (e.g., program_delivery_type) and column_value (e.g., Government Delivery), then specify “show” or “hide” (without quotes) for each group.

## Change the labels for columns in the data as seen by the views

1. Open the facilitator_database_main file.
2. In the show_columns sheet, change the relevant value(s) in the column_label column. An empty cell indicates to use the value in the column_name column.

## Change the order and fill colors of columns in the data

1. Open the facilitator_database_main file.
2. In the show_columns sheet, reorder the rows and set their fill colors as desired.

## Change how facilitator data are sorted in the views

1. Open the facilitator_database_main file.
2. In the sorting sheet, add or remove rows or modify values as desired.
    1. To sort by a given column in standard (or reverse) lexicographical order, enter the appropriate column_name and enter the column_value as “*ascending*” (or “*descending*”), without the quotes.
    2. To sort by a given column in a custom order, enter one row for each specific column_value.
    3. Sorting will proceed sequentially from top to bottom of the sorting sheet.

## Change who has access to a particular view of the data

1. Open the facilitator_database_main file.
2. In the viewers sheet, add or remove rows or modify values as desired.

## Change who receives an email when the code runs

1. Open the facilitator_database_main file.
2. In the maintainers sheet, add or remove rows or modify values as desired.

## Change who can edit the definitions of the views

1. Open the facilitator_database_main file.
2. Click on Share.
3. Add or remove Editor permissions as desired.

## Change which columns in the data contain dates

1. Open the facilitator_database_main file.
2. In the date_columns sheet, add or remove values in the column_name column.

## Change the widths of columns in the data

1. Open the facilitator_database_main file.
2. In the column_widths sheet, add or remove rows or modify values as desired. Numbers in the column_width column correspond to pixels.