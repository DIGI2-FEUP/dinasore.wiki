
## Requirements

* [Python 3.6 or 3.7](https://www.python.org/downloads/) - used to run the DINASORE project;
* [4DIAC-IDE](https://www.eclipse.org/4diac/en_dow.php) - used to draw the graphic configuration (after the download you only need to run the executable).

## DINASORE Installation 
To install the DINASORE project using Python, you must use the following commands:

1. Clone the repository;
2. Move to the DINASORE folder and **install** the DINASORE **requirements** using **pip**;
3. (OPTIONAL) Run the **unitary tests** to check if is everything ok (it could take a time (approximately 1 minute));
4. Run the project, using this flags to specify some parameters:
   * **-a**: the IP address 
   * **-p**: the 4DIAC-IDE port  
   * **-u**: the OPC-UA port 
   * **-l**: the logging level witch could be **ERROR**, **WARN** or **INFO**
5. Check the file *.../resources/error_list.log* to view all the **errors** and the file *.../resources/data_model.xml* to view the **current configuration** in the DINASORE.

```bash
git clone https://github.com/SYSTEC-FoF-FEUP/dinasore-ua.git

cd dinasore-ua
# Install the requirements
pip install -r requirements.txt

# OPTIONAL: takes approx. 1 min
python tests/__init__.py

# Default values: <ip_address>=localhost, <port_diac>=61499, <port_opc>=4840 and <log_level>=ERROR
python core/main.py -a <ip_address> -p <port_diac> -u <port_opc> -l <log_level>
```
