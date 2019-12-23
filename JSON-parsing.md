
json formatter: http://jsonformatter.curiousconcept.com/ or https://jsonformatter.org

JSONObject obj = new JSONObject();

	obj.put("name", "mkyong.com");

	obj.put("age", new Integer(100));
 
	JSONArray list = new JSONArray();

	list.add("msg 1");

	list.add("msg 2");

	list.add("msg 3");



                           JSONObject jsonObject = jsonApi.getDevices();
				System.out.println(jsonObject.getClass());
				
				System.out.println(jsonObject.get("devices"));
				
				JSONArray interfaces = (JSONArray) jsonObject.get("devices");
				for(int i=0; i<interfaces.size(); i++){
					JSONObject inter = (JSONObject) interfaces.get(i);
			   		Long name = (Long) inter.get("ipAddress");
					System.out.println(name);
				}