#praxyk_client documentation v0.1

###This is the script that will wrap our python bindings like the devops_client.py script.
It is run by typing 'praxyk_client' from the command line

Users will be prompted with a similar interface to our devops client script
  
  -i.e. they can enter combinations of nouns and verbs such as "login", 
    "get transactions" "get results", or "start transaction [filename]+", etc.
  
  -if the requested action is not supported a message will tell the user
    and remind them that they can press help if so.

###Command line arguments:
  --root: checks for a valid root auth token in the config file, if none exists the
    script terminates with an error message

  --debug: turns on debugging statements

  --quiet: turns off default mode of printing lots of output to describe the results
    of each command

###Actions to be implemented (possible command name combinations in parenthesis):
  -USER:

    -(login): log in to praxyk api and store user auth token in ~/.praxyk_client/config
        if it does not already exist
      -also check if the user would like to load data from config on boot (could be optional)
        -make sure auth is still valid, otherwise prompt user to log in again

    -(logout/exit/quit): exits the utility

    -(display user): prints out information about the user who is currently logged in

    -(register): post to the praxyk api after prompting the user for an email and password (with confirmation by entering it twice)
      -upon successful registration and generation of confirmation email through the api the user will be prompted to check their email and confirm so their account will be "active"

  -TRANSACTION(s):

    -(initiate/begin/start transaction $service_name [$filename]+): attempts to send a transaction
      request to the API, first checking that all given filenames exist (not that they are a valid
      format, this is handled by the API) and then prints out the data about the transaction to the
      user who initiated it.
    
    -(display transactions [$pagination_options]):
      display information about the user's transaction history in a similar way to how they are displayed on the webpage

      -possibly even have page advancement commands like 'next' and 'prev' that can be used after a 'get transactions' call, but after a non transaction call produce an error

    -(display transaction $transaction_id):
      displays information about the given transaction to the user

    -(cancel transaction $transaction_id):
      cancels the transaction given by transaction id, and prints information about the query if applicable

  -RESULTS:

    -(display result [$transaction_id]) displays a printout of the results of a transaction id,
      produces errors if the transaction isn't complete or something.

    -(display results [$pagination_options]) displays the paginated results for the user in a similar manner to 
