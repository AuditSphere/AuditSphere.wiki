Install [Wireshark](https://www.wireshark.org/download.html) 

Open Command Prompt (CMD) as Administartor

Create a Directory in `C:/Users/<USERNAME>/`

```
mkdir AuditSphere-Agent & cd AuditSphere-Agent
```

Download Agent for Windows from Github

```
curl -L -k "https://github.com/AuditSphere/AuditSphere/releases/download/0.01/Windows_Agent_0.01.zip" -o Windows_Agent_0.01.zip
```

Extract files

```
tar -xf Windows_Agent_0.01.zip & del -f Windows_Agent_0.01.zip
```

Setup and activate python virtual environment

```
python -m venv venv & venv\Scripts\activate
```

Install requirements

```
pip install -r requirements.txt
```

Install NSSM - the Non-Sucking Service Manager for creating windows service

```
curl https://nssm.cc/release/nssm-2.24.zip -o nssm-2.24.zip
```

Extracting files

```
tar -xf nssm-2.24.zip & del -f nssm-2.24.zip
```

Creating a windows service for our python agent

```
nssm-2.24\win64\nssm.exe install "AuditSphere-Agent" "C:/Users/<USERNAME>/AuditSphere-Agent/venv/Scripts/python.exe" "c:/Users/<USERNAME>/AuditSphere-Agent/agent.py" "-c c:/Users/<USERNAME>/AuditSphere-Agent/config.json"
```

Starting service

```
nssm-2.24\win64\nssm.exe start "AuditSphere-Agent"
```

Stopping service

```
nssm-2.24\win64\nssm.exe start "AuditSphere-Agent"
```

Removing service

```
nssm-2.24\win64\nssm.exe remove "AuditSphere-Agent"
```

