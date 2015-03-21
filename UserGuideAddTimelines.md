Recent versions of Elastichsearch makes is necessary to add the nested type mapping for timesketch_labels before the index is populated with data. Until we have written a proper timesketch frontend you need to apply a minimal change to the elastic output plugin in plaso.

To find it you can run:

    $ locate elastic.py | grep plaso
    ../site-packages/plaso/output/elastic.py

Edit this file, on line 194, make the following change:

    mapping = {
        self._doc_type: {
            u'_timestamp': {
                u'enabled': True,
                u'path': 'datetime',
                u'format': 'date_time_no_millis'
            },
            u'properties': {u'timesketch_label': {'type': 'nested'}}
        }
    }

You need to add:
u'properties': {u'timesketch_label': {'type': 'nested'}}

If you haven’t added a user to timesketch yet, this is how to do it:

    $ tsctl add_user -u USERNAME

Then, run psort to create the index in Elasticsearch:

    $ psort.py -o Elastic --document_type plaso_event --elastic_server_ip 127.0.0.1 --elastic_port 9200 timeline.plaso

It will output something similar to:

    [INFO] Starting new HTTP connection (1): 127.0.0.1
    Inserting data................................................................................................................................................... 
    [DONE]
    ElasticSearch index name: 65ab827336db40399c7bd80d393c250e
    [INFO] Output processing is done.
    [INFO] 
    *********************************** Counter ************************************
    [INFO]             Stored Events : 1076807
    [INFO]           Events Included : 1076701
    [INFO]        Duplicate Removals : 343397


Now we need to add this to Timesketch. Copy the index name (bolded above) and run the following command:

    $ tsctl add_index --name student-pc2 --index 65ab827336db40399c7bd80d393c250e --user USERNAME

After this, you will be able to add the timeline in the UI.