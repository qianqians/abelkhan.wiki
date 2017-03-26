## hub调用client
* 调用client上的一个类的函数  
public void hub.hub.gates.call_client(string uuid, string module, string func, params object[] _argvs);
* 调用所有client上的一个类的函数  
public void hub.hub.gates.call_global_client(string module, string func, params object[] _argvs);
* 调用一组client上的一个类的函数  
public void hub.hub.gates.call_group_client(ArrayList uuids, string module, string func, params object[] _argvs);
  
  
  

## client调用hub
* client连接到hub  
public void client.connect_hub(string hub_name);
* 调用hub上的一个类的函数  
public void client.call_hub(string hub_name, string module_name, string func_name, params object[] _argvs);