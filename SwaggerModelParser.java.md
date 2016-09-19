package com.mithra.dialTest;

import io.swagger.models.ArrayModel;
import io.swagger.models.Model;
import io.swagger.models.Swagger;
import io.swagger.models.properties.ArrayProperty;
import io.swagger.models.properties.ObjectProperty;
import io.swagger.models.properties.Property;
import io.swagger.models.properties.RefProperty;
import java.util.HashSet;
import java.util.LinkedHashMap;
import java.util.Map;

import com.mithra.dialTest.common.utils.StringUtils;
import com.mithra.dialTest.model.ResttestModel;

/*
 * @jayce
 */

public class SwaggerModelParser {
	public Swagger swagger;
	public LinkedHashMap<String, ResttestModel> modelMap;
	public HashSet<String> definitionObjSet;
	public LinkedHashMap<String,String> modelJsonMaps;
	
	public SwaggerModelParser(Swagger swagger){
		this.swagger = swagger;
		definitionObjSet = new HashSet<String>();
		modelMap = new LinkedHashMap<String, ResttestModel>();
		modelJsonMaps = new LinkedHashMap<String,String>();
	}
	
	/*
	 *  convert all model to jsondata
	 */
	public void magicTransform(){
		 procedureDefinition();
		 for(String key : modelMap.keySet()){
			 String json = myPickle(modelMap.get(key));
			 if(json.charAt(1)=='[') json = json.substring(1, json.length()-1);  // normalize output
			 modelJsonMaps.put(key, json);
		  }
	}
	
	/*
	 * get json-map
	 */
	public LinkedHashMap<String,String> getJsondatas(){
		return modelJsonMaps;
	}
	
	/*
	 *  convert swagger-definition to MyModel Map
	 */
	public  LinkedHashMap<String, ResttestModel> procedureDefinition(){
		if (swagger != null) {
			Map<String, Model> definitionMap = swagger.getDefinitions();
			definitionObjSet.addAll(definitionMap.keySet());
			for(String key :definitionMap.keySet()){
				Model mo = definitionMap.get(key);
				ResttestModel mymodel = new ResttestModel();
				mymodel.modelName = key;
				mymodel.propertyMap = new LinkedHashMap<String,String>();
				if(mo instanceof ArrayModel){ // ArrayModel
					ArrayModel am = (ArrayModel)mo;
					Property pt = am.getItems();
					procedureProperty("", pt, mymodel);  // arrayModel key == null
				}
				else{   //common Model
					Map<String,Property> propertiesMap = mo.getProperties();
					for(String key1:propertiesMap.keySet()){
						Property pt = propertiesMap.get(key1);
						procedureProperty(key1, pt, mymodel);
					}	
				}
				modelMap.put(key, mymodel);
			}
		}
		
		return modelMap;
	}

	/*
	 *  procedure each property
	 */
	public  void procedureProperty(String key, Property pt, ResttestModel mymodel){
		String ptType = pt.getType();
		if(ptType == "object"){  //object have it's self definition
			if(key==""){  // arrayModel
				ObjectProperty opt = (ObjectProperty)pt;
				String newObjKey = "_random_" + StringUtils.getRandomString(10);  // virtual key ..
				createModel(newObjKey, opt);
				mymodel.propertyMap.put(newObjKey, "array_object_"+newObjKey);
			}
			else{  	//  create a model when needed, create model need key.
				String newObjKey = key;
				if(!definitionObjSet.contains(key)){ // create model, add some flag to distinguish different model. ??
					newObjKey = mymodel.modelName + "_" + key;
					createModel(newObjKey, pt);
				}
				mymodel.propertyMap.put( newObjKey, "object");
			}
		}
		else if(ptType == "array"){  //ArrayProperty, array-array is not supported.
			ArrayProperty apt = (ArrayProperty)pt;
			if(apt.getItems().getType()=="ref"){
				RefProperty rpt = (RefProperty)(apt.getItems());
				mymodel.propertyMap.put(key, "array_object_"  +rpt.getSimpleRef() );
			}
			else if(apt.getItems().getType()=="object"){  // inline defined obj.
				createModel(key, apt.getItems());
				mymodel.propertyMap.put(key, "array_object_"+key);
			}
			else { // basic type, array-array is not supported.
				mymodel.propertyMap.put(key, "array_" + apt.getItems().getType() );  // pickle it in the pickle function.
			}
		}
		else if(ptType == "ref"){ 
			RefProperty rpt = (RefProperty)pt;
			if(key==""){ // array model
				mymodel.propertyMap.put(rpt.getSimpleRef(),"array_object__random_");
			}
			else{
				mymodel.propertyMap.put(rpt.getSimpleRef(), "object");  // put(key, "object_$ref")
			}
		}
		else {
			mymodel.propertyMap.put(key, pt.getType());
		}
	}
	
	/*
	 *  createModel for self inline definition object
	 *  `ref` obj will resolved in pickle stage.
	 */
	public void createModel(String key, Property pt){
		ResttestModel mymodel = new ResttestModel();
		mymodel.modelName = key;
		mymodel.propertyMap = new LinkedHashMap<String,String>();
		ObjectProperty opt = (ObjectProperty)pt;
		Map<String,Property> propertiesMap = opt.getProperties();
		for(String key1:propertiesMap.keySet()){
			Property pttemp = propertiesMap.get(key1);
			procedureProperty(key1, pttemp, mymodel);
		}	
		definitionObjSet.add(key);
		modelMap.put(key, mymodel);
	}
	
	/*
	 * pickle each model, one model may contains other model
	 */
	public  String myPickle(ResttestModel mm){
		String jsonString = new String();
		jsonString = "{";
		int lenOfKeys = mm.propertyMap.keySet().size();
		int cx = 0;
		String keyTemp = ""; 
		for(String key:mm.propertyMap.keySet()){
			String value = mm.propertyMap.get(key);
			cx ++;
			if(value=="object"){
				jsonString += "\"";
				keyTemp = key;
				if(key.startsWith(mm.modelName + "_")) keyTemp = key.substring(mm.modelName.length()+1); // remove prefix(add prefix to distinguish different obj with same name).
				jsonString += keyTemp;
				jsonString += "\":";
				jsonString += myPickle(modelMap.get(key));
			}
			else if(value.startsWith("array")){
				 if(value.startsWith("array_object_")){
					String objKey = key;  // key ��Чʱ��key ��  `key`, value����ض���keyΪ����key(arrayModel , value==array_object__random)ʱ��key����ض���.
				    if(!value.startsWith("array_object__random_")){
				    	jsonString += "\""; 
				    	keyTemp = key;
						if(key.startsWith(mm.modelName + "_")) keyTemp = key.substring(mm.modelName.length()+1);
						jsonString += keyTemp;
						jsonString += "\":";
						objKey = value.substring(13); // start with ` array_object_`
				    }
					jsonString += "[";
					jsonString += myPickle(modelMap.get(objKey));
					jsonString += "]";
				}
				else {   // arrayBasicType
					String typeValue = value.substring(6);  // start with `array_`
					jsonString += "\""; 
					jsonString += key;
					jsonString += "\":";
					jsonString += "[\"";
					jsonString += typeValue;
					jsonString += "\"]";
				}
			}
			else{
				jsonString += "\"";
				jsonString += key;
				jsonString += "\":";
				jsonString += "\"";
				jsonString += value;
				jsonString += "\"";
			}
			if(cx<lenOfKeys && value!="array")  // the last item do not add `,`
			jsonString += ",";
		}
		jsonString += "}";
	return jsonString;
}
	
}
