# DataMotion Studio support

DataMotion Studio from Jotech turns local Excel and CSV tables into animated charts on Windows.

## Make your first video

1. Open the app to explore the illustrative clean energy dataset, or choose **Open** and select your own spreadsheet. Use UTF-8 CSV or the first worksheet of an XLSX workbook. Put periods in the first column and one numeric series in each subsequent column. Give each column a unique name.
2. Choose **Bar chart race** or **Line growth**. Adjust the title, value units, palette and series limit. Drag the timeline to inspect a period.
3. Under **Video**, select landscape, portrait or square, 30 or 60 fps, and a duration of 3–120 seconds. Choose **Export video** and give the video a new filename. MP4 uses Windows Media Foundation. Windows N editions may require the Media Feature Pack. Transparent WebM requires a local FFmpeg installation that includes the libvpx-vp9 encoder.
4. Choose **Save project** to retain the data and settings in a .dmsproj file. Reopen that file with **Open**.

## Troubleshooting

- An import error identifies the row or column that needs attention. Use a number in every series cell. For formula cells, save the workbook with calculated values first.
- The editor accepts up to 10,000 periods, 64 numeric series and a 32 MB input file. Split larger datasets or choose a smaller first worksheet.
- If export stops, choose a writable folder and a new filename. Cancelled exports leave the input intact. After a power loss, remove any .datamotion-*.partial.mp4 or .partial.webm file left in the destination folder after closing the app.
- For a support question, [open a support issue](https://github.com/HAYMOHSEN/datamotion-studio-support/issues). Include the Windows version, app version and the error text. A small invented dataset is enough to demonstrate a problem. Issues are public.

[Privacy policy](PRIVACY.md)
