```json
{
    "interface": "",
    "url": "",
    "basic-auth": "",
    "save_to_file": true,
    "num_files": 30,
    "logs_directory": "",
    "pcap_files": ""
}
```

**interface**: Set the name of the network interface used for packet capture. Network interface names should match one of the names listed in "dumpcap -D". For example "Ethernet 3" is a network interface on my Local Area Network (LAN).

![image](https://github.com/user-attachments/assets/7120d756-d52e-4119-ba1d-39275f7d9859)

**url**: Set the URL of your log management solution. Currently json HTTP Post request is sent. If no URL is set logs won't be sent.

**basic-auth**: Set the basic-auth of your log management solution.

**save_to_file**: Set true if want to save logs locally in a file, false if not required.

**num_files**: if save_to_file set to true. this option is used to configure number of logs files to keep. Currently log files are rotated each day.

**logs_directory**: Set the path of directory where to save log files.

**pcap_files**: Set the path of directory where pcap files would be save temporarily, use ramdisk solution like ImDisk for better performance.

