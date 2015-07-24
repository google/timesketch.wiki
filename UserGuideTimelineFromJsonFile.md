You can now ingest timeline data from a JSON file. The format of the objects need a couple of mandatory attributes:
* message
* timestamp
* datetime
* timestamp_desc

Example:

    [
     {
      "message": "A message",
      "timestamp": 123456789,
      "datetime": "2015-07-24T19:01:01+00:00",
      "timestamp_desc": "Write time",
     },
     ...
    ]

Then you can create a new Timesketch timeline from the file:

    $ tsctl json2ts --name my_timeline --file timeline.json

NOTE: The whole file will be read into memory, so this dos not scale to very large files. We plan on creating a CSV importer for this purpose.