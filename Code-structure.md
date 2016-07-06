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