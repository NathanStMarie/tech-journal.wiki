### Install DHCP Services on DHCP01
* Use `sudo yum install dhcp`
* Elevate to root with `sudo -i`
* Enter the following into the /etc/dhcp/dhcp.conf file (but domain-name is "nathan.local")
    * ![](https://lh3.googleusercontent.com/a3pDGRrNzTY7qki2p9saDAmRw_SM-G5dnbsBreqqXheEJahMnfy2NXJq8WkHgRAL7DJUIvU-9rLskKUfBa7N81Y5whloxwQoDPSsPvMLtgibmaJOmaJXJBDlhr7HX4xqdoVdweT90N6FxB40QZQ4pfujm7nsslGOb9L6FFc7XXgAkvUnaP2CEH9juZm9vcVcYV007UaJbxGq4sLOVJQJWnqwVO16JxMfU7s5qwumEMrrLljdWEMO8bwzlqlDvowV8ZwMP7rwwFFb0DfPxZbFXu9LjtfVMH72TFZhwWwTYgDVrO0ztBFjpb5txWsPKuAKw1ORyc5K4E3OH_G1Y99t93x-ZULfiDa-oHIqX5QC9JnzVxtpbJJAKePGHzLUR7FUu7rh58tXtbLHuC3mXeq1TSqmZMmbiJmdvqjjkKfOt2eb-f2_jOoYqbPzyB4sgKxMORXy4XoA2D_8b5rLDIowlfYfT8g1qyaWN9n2jw8_cI7Vwv15he1HKTT73mhUQwUXlDuWjbCwJFRI3fR6v3888mY4aXFHzB6ef7QIPkqlDkIeEWSuS7QPyLq-VEjS7QWnuVW8UxKDYimCFe_8U8Fj20GDg_4-OxA9Q0DCK5y78vgSh3V7y9ancA9xJN0eHU6m2vqsvP_1cjl1tvEiTJjX7xVSSGbzAg1n88rFW2IsLU4a26jBapkr5SI=w448-h266-no)
* Save the file and then restart dhcpd service:
    * `systemctl start dhcp`
* Enable the service to start at boot: 
    * `systemctl enable dhcpd`
* Then, add dhcp to the firewall-cmd rules:
    * `firewall-cmd --add-service=dhcp --permanent`
    * `firewall-cmd --reload`
    * `firewall-cmd --list-all` (should show dhcp under services: ) 
### Windows 10 DHCP Client 
* As an admin, go back to wks01 and change IP address and DNS server to be configured automatically.
