### The Main Function
In the `main` function, command line is parsed and config file is read. Then simulation is started: 

    int main( int argc, char *argv[] )
    { 
    ...
        //// Parse command line
        parse_cmd_line( argc, argv, config_file );
        //// Read config
        Config conf( config_file );
        if ( mpi_process_rank == 0 )
            conf.print();
        // run simulation
        pic_simulation( conf );
    ...
    }

Before time evolution is started, all necessary data structures are initiated (`Domain dom( conf );`).
Then fields in the domain produced only by inner regions and boundary potentials 
(without any particles) are evaluated and written to disk. After that, particle simulation is started. 

    void pic_simulation( Config &conf )
    {
        Domain dom( conf );
            
        // fields in domain without any particles
        dom.eval_and_write_fields_without_particles( conf );
        // run simulation
        dom.run_pic( conf );
        
        return;
    }

_todo: write minimal explanation about rest of the code_

### Time Evolution Algorithm
The central part of the program is time evolution procedure.
It is defined in `Domain` class. 
An idea behind `Domain` is to contain all information necessary for simulation.


Time evolution loop is located in `run_pic` procedure: it is started after some preparations,
and each iteration it prints writes some information to stdout, actually advances simulation
one step forward and checks whether or not it is time save current results on disk:

    void Domain::run_pic( Config &conf )
    {
        ...
        for ( int i = current_node; i < total_time_iterations; i++ ){
	    if ( mpi_process_rank == 0 ){
	        std::cout << "Time step from " << i << " to " << i+1
	    	      << " of " << total_time_iterations << std::endl;
	    }
            advance_one_time_step();
    	    write_step_to_save( conf );
        }
    
        return;
    }


