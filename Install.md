
## Requirements

* [[Python 3.6 or 3.7](https://www.python.org/downloads/)] - used to run the DINASORE project;
* [[4DIAC-IDE](https://www.eclipse.org/4diac/en_dow.php)] - used to draw the graphic configuration.

## DINASORE Installation 
To install the DINASORE project using Python, you must use the following commands:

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
