********************************************************************************
# Configuration:  

##  "xconfig100zero.txt" (Directly from the .txt)  

###   Line 1: (Respectively)  
        int seed_, int election_day_length_hours_, int time_to_vote_mean_,  
        int min_expected_to_simulate_, int max_expected_to_simulate_,  
        int wait_time_that_is_too_long_, int number_of_iterations_  
###  Line 2: (Respectively) (Directly from the .txt)  
        double arrival_zero_, vector<double> arrival_fractions_ (13 'double' line)  

    'Double' Column:  
  
  General Functions:
  
    int GetMaxServiceSubscript() conts{}  
      This returns 'static cast<int>(actual_serice_times_.size() - 1)'  

    void ReadConfiguration(instream){}  
      Takes in the 'config_stream' Scanner.  
      'config_stream' is using the config file defined by argument 1 in the
command line execution.  
      After 'config_stream' opens the configuration file (xconfig100zero.txt),  
ReadConfiguration() is the first major function call by 'main.cc'  
      The 2 lines of the .txt file are scanned and used to, as obviously titled,  
set up a configuration as a basis for the rest of the program.  
      ReadConfiguration() also opens a new .txt file within the function call,  
"dataallsorted.txt," and adds the integers to 'actual_service_times_.'  
  
Simulation:  
  Functions:  
    ReadPrecincts() {}  
      The first function execution is 'ReadPrecincts()' which takes in the  
'pct_stream' of type 'Scanner.'  
      'pct_stream' is using the precinct file 'xpctfile.txt' which is defined  
by argument 2 in the command line execution.  
      As the data is read, each line is used to create a new Precinct, via  
OnePct::ReaData(),  that is then added to the map 'pcts_'. The key is defined  
by OnePct::GetPctNumber().  
  
OnePct:  
  "xpctfile.txt'  
    Example: (Line 1)  
      000 XXX00000 19.2 10101 0 235 8 10.1 0 0 0  

      000      - pct_number_
      XXX00000 - pct_name_
      19.2     - pct_turnout_ (percentage?)
      10101    - pct_num_voters_
      0        - pct_expected_voters_
      235      - pct_expected_per_hour_
      8        - pct_stations_
      10.1     - pct_minority_
      0        - stat1   /
      0        - stat2 --| These are local variables within OnePct::ReadData()
      0        - stat3   \
