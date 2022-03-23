Linux package install 모음!!

      ## snmp install  - ubuntu
       <br>  
       01) apt-get install snmp
       02) apt-get install snmpd
       <br>

      ## snmp install  - centos
       <br>  
       01) yum install net-snmp
       02) vi /etc/sysconfig/snmpd
           -------------------------------------
           OPTIONS="-LS1-5d -Lf /dev/null -p /var/run/snmpd.pid"
           ## -LS: log level
           ## -LS1-5d: 1,2,3,4,5,d
              0 or ! for LOG_EMERG,
              1 or a for LOG_ALERT,
              2 or c for LOG_CRIT,
              3 or e for LOG_ERR,
              4 or w for LOG_WARNING,
              5 or n for LOG_NOTICE,
              6 or i for LOG_INFO, and
              7 or d for LOG_DEBUG.
           ## -Lf: log file ... /dev/null ...
           --------------------------

       03) vi /etc/snmp/snmpd.conf
           ------------------------------------
           ######  sec.name  source          community
           com2sec readonly        192.168.0.0/16  netadmin
           com2sec readonly        127.0.0.1       netadmin
           #
           ###### group.name sec.model  sec.name
           group  readGroup  any        readonly
           #
           ######                 context sec.model sec.level prefix read       write  notif
           access  readGroup      ""      any       noauth    0      all        none   none
           #
           ------------------------------------

       04) snmpd enable and start 
          systemctl enable snmpd
          systemctl start snmpd



       <br>



   
## 작성 SAMPLE 필수 설치 SW

 01) python
 02) httpie
     - python 설치후 
     - pip install httpie
 03) java SDK ... java 10 이하 version 설치... 

## java관련 환경변수 설정

   JAVA_HOME<br>
   PATH=%JAVA_HOME%\bin<br>
   classpath=%classpath%;.<br>
