# Linux-project

A structured project written in shell scripting which gives detailed information about perfromance and memory usage of the processes which are running.

#!/bin/bash

# Linux PDI - Performance PID Monitor Script
# Monitors CPU, Memory and Process Information
                                                                                                                                                                  
                                                       echo "    LINUX PERFORMANCE PID MONITOR     "


while true
do
 
    echo "1. Show Top 10 CPU Consuming Processes."
    echo "2. Show Top 10 Memory Consuming Processes."
    echo "3. Monitor Specific PID."
    echo "4. Open htop."
    echo "5. Exit."
  
    read -p "Enter your choice:- " choice

    case $choice in

        1)
            echo "Top 10 CPU Consuming Processes."
            ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head -n 11
            ;;

        2)
            echo "Top 10 Memory Consuming Processes."
            ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%mem | head -n 11
            ;;

        3)
            read -p "Enter PID of the process to monitor:- " pid
            if ps -p $pid > /dev/null
            then
                echo "Monitoring PID: $pid"
                ps -p $pid -o pid,ppid,%cpu,%mem,stat,etime,cmd
            else
                echo "Invalid PID!"
            fi
            ;;

        4)
            echo "Opening htop...."
            htop
            ;;

        5)
            echo "Exiting...."
            exit 0
            ;;

        *)
            echo "Invalid Option"
            ;;

    esac

    echo ""
    read -p "Press Enter to continue..."
    clear

done
