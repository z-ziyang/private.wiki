package com.mithra.dialTest;

import io.swagger.models.HttpMethod;
import io.swagger.models.ModelImpl;
import io.swagger.models.Operation;
import io.swagger.models.Path;
import io.swagger.models.RefModel;
import io.swagger.models.Response;
import io.swagger.models.Swagger;
import io.swagger.models.parameters.BodyParameter;
import io.swagger.models.parameters.Parameter;
import io.swagger.models.properties.Property;
import io.swagger.models.properties.RefProperty;
import io.swagger.parser.SwaggerParser;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.Iterator;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Map.Entry;

import com.mithra.dialTest.model.DialTemplate;
import com.mithra.dialTest.model.ParameterInfo;
import com.mithra.dialTest.model.ResponseInfo;

/**
 * @author z81019502
 * 
 */
public class SwaggerTemplateParser {

	private String swaggerUrl;
	private Swagger swagger;
	private List<DialTemplate> dialTemplates;
	private SwaggerModelParser modelParser;
	private LinkedHashMap<String, String> modelMap;

	public SwaggerTemplateParser(String swaggerUrl) {
		super();
		this.swaggerUrl = swaggerUrl;
		this.swagger = new SwaggerParser().read(this.swaggerUrl);
		modelParser = new SwaggerModelParser(this.swagger);
		modelParser.magicTransform();
		this.modelMap = modelParser.getJsondatas();
	}

	@SuppressWarnings({ "unchecked", "rawtypes" })
	public List<DialTemplate> parserTemplate() {
		dialTemplates = new ArrayList<DialTemplate>();
		DialTemplate dialTemplate = null;
		Iterator iterator = swagger.getPaths().entrySet().iterator();
		while (iterator.hasNext()) {
			Entry<String, Path> dialentry = (Entry<String, Path>) iterator
					.next();
			Path path = dialentry.getValue();
			HashMap<HttpMethod, Operation> maps = (HashMap<HttpMethod, Operation>) path
					.getOperationMap();
			Iterator it = maps.entrySet().iterator();
			while (it.hasNext()) {
				dialTemplate = new DialTemplate();
				dialTemplate.setOperateBasePath(swagger.getBasePath());
				dialTemplate.setOperateHost(swagger.getHost());
				dialTemplate.setOperateName(dialentry.getKey());
				Map.Entry<HttpMethod, Operation> en = (Entry<HttpMethod, Operation>) it
						.next();
				dialTemplate.setMethodType(en.getKey().name());
				Operation op = en.getValue();
				dialTemplate.setOperateSummary(op.getSummary());

				List<Parameter> parameters = op.getParameters(); // set ParameterInfo
				List<ParameterInfo> parameterInfos = new ArrayList<ParameterInfo>();
				if (parameters != null) {
					ParameterInfo parameterInfo = null;
					for (Parameter parameter : parameters) {
						parameterInfo = new ParameterInfo();
						parseSwaggerParameter(parameterInfo, parameter);
						parameterInfos.add(parameterInfo);
						parameterInfo = null;
					}
				}
				dialTemplate.setParameterInfos(parameterInfos);

				List<ResponseInfo> responseInfos = new ArrayList<ResponseInfo>();// set ResponseInfo
				if (op.getResponses() != null) {
					Iterator responseIt = op.getResponses().entrySet()
							.iterator();
					ResponseInfo responseInfo = null;
					while (responseIt.hasNext()) {
						responseInfo = new ResponseInfo();
						Entry<String, Response> reEtry = (Entry<String, Response>) responseIt
								.next();
						responseInfo.setResponseName(reEtry.getKey());
						Response res = reEtry.getValue();
						responseInfo.setResponseSummary(res.getDescription());
						if (res.getSchema() != null) {
							responseInfo.setResponseType(res.getSchema()
									.getType()); // set ResponseBody
							
							if (res.getSchema().getType().equals("ref")) {// reference Type
								RefProperty property = (RefProperty) res
										.getSchema();
								String key = property.get$ref()
										.substring(
												property.get$ref().lastIndexOf(
														"/") + 1);
								responseInfo.setResponesbody(modelMap.get(key));
							}

						}
						responseInfos.add(responseInfo);
						responseInfo = null;
					}
				}
				dialTemplate.setResponseInfos(responseInfos);
				dialTemplates.add(dialTemplate);
				dialTemplate = null;
			}
		}
		return dialTemplates;
	}

	/**
	 * parse parameter info
	 * @param parameterInfo
	 * @param parameter
	 */
	@SuppressWarnings({ "unchecked", "rawtypes" })
	private void parseSwaggerParameter(ParameterInfo parameterInfo,
			Parameter parameter) {
		parameterInfo.setParameterName(parameter.getName());
		parameterInfo.setParameterSummary(parameter.getDescription());
		parameterInfo.setParameterType(parameter.getIn());
		if (parameter.getIn().equals("body")) {

			BodyParameter bd = (BodyParameter) parameter;

			if (bd.getSchema() instanceof ModelImpl
					&& bd.getSchema().getProperties() != null) {
				Iterator ior = bd.getSchema().getProperties().entrySet()
						.iterator();
				StringBuilder bdBuilder = new StringBuilder("{");
				while (ior.hasNext()) {
					Entry<String, Property> ry = (Entry<String, Property>) ior
							.next();
					if (ry.getValue().getType().equals("ref")) {
						RefProperty property = (RefProperty) ry.getValue();
						String key = property.get$ref().substring(
								property.get$ref().lastIndexOf("/") + 1);
						bdBuilder.append("\"").append(ry.getKey())
								.append("\":");
						bdBuilder.append(modelMap.get(key));
						bdBuilder.append(",");

					} else {
						bdBuilder.append("\"").append(ry.getKey())
								.append("\":");
						bdBuilder.append("\"").append(ry.getValue().getType())
								.append("\",");
					}
				}
				parameterInfo.setParameterBody(bdBuilder.substring(0,
						bdBuilder.length() - 1)
						+ "}");
			}
			if (bd.getSchema() instanceof RefModel) { // RefModel
				RefModel rfModel = ((RefModel) bd.getSchema());
				if (!rfModel.get$ref().equals("")) { 
					String key = rfModel.get$ref().substring(
							rfModel.get$ref().lastIndexOf("/") + 1);
					String modelInfo = this.modelMap.get(key);
					parameterInfo.setParameterBody(modelInfo);
				}
				rfModel = null;
			}
		}
	}

}
