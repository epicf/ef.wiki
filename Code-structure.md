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