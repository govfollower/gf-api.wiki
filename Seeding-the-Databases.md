The GovFollower API database contains several files in the assets directory that contain default data for the tables in the database. These include:

1. CSV File with all the States, their abbreviations, and number of voting districts.
2. JSON File containing basic information for all House Representatives as of May 2017.
3. JSON File containing basic information for all Senate Representatives as of May 2017.

In order to insert this seed data into the database, you need to run several commands from the rails console.

1. First launch the rails console in your command line.
    
    rails c

2. Once the rails command line interface opens, run the following command to seed the states table.

    CsvImporters::UsStatesImporter.new().perform

3. In the rails command line interface, run the command to seed the districts table.

    CsvImporters::DistrictsImporter.new().perform

4. In the rails command line interface, run the command to seed the house_reps table.

    JsonImporters::HouseImporter.new().perform

5. In the rails command line interface, run the command to seed the senate_reps table.

    JsonImporters::SenateImporter.new().perform

That should fill your states, districts, house_reps and senate_reps tables with data.