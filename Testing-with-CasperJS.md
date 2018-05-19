*casper test <filename>* //neeeds to specify when running a test
// when scripts ran in test mode casper object created automatically

begin a casper test suite
casper.begin(<test description>, <number of tests>, <callback (casper.start might go here)>)
  
casper.start(<url>, <callback (assert statements go here)>)

casper.then(<callback (assert statement)>)

test.assert(<statement>, <message>)

casper.run(<callback (test.done())>)

