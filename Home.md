Welcome to the cv2sna wiki!

The script defines functions for validating IPv4 addresses, getting all IP addresses and group names from Cyber Vision 
associated with a group name, and updating Stealthwatch host groups with a list of IP addresses. 
Script calls get_components_ip() to retrieve all IP addresses and group names from Cyber Vision platform. 
If the function returns a dictionary, the script creates a Pandas DataFrame and exports it to a CSV file. 
Then, the script iterates over a list of group names, retrieves the associated IP addresses, 
gets the ID of the host group from Cyber Vision, and updates the host group with the list of IP addresses 
using the update_IP_hostgorup() function.
