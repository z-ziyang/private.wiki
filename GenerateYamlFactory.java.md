package com.mithra.dialTest;

import java.io.BufferedWriter;
import java.io.File;
import java.io.FileWriter;
import java.util.List;

import com.mithra.dialTest.common.Constant;
import com.mithra.dialTest.common.utils.JsonFormatUtil;
import com.mithra.dialTest.model.DialTemplate;
import com.mithra.dialTest.model.ParameterInfo;
import com.mithra.dialTest.model.ResponseInfo;

/**
 * generate yaml template
 * 
 * @author z81019502
 * 
 */
public class GenerateYamlFactory {
	private String url;

	public GenerateYamlFactory(String url) {
		super();
		this.url = url;
	}

	public void generateYamlTempl() throws Exception{
		String fname = getFname();
		String templatePath = Constant.TEMPLATE_BASE_PATH + fname + ".yaml";

		SwaggerTemplateParser parser = new SwaggerTemplateParser(this.url);
		List<DialTemplate> dialTemplates = parser.parserTemplate();

		File yamlfile = new File(templatePath);

		BufferedWriter bw = new BufferedWriter(new FileWriter(yamlfile));
		// //////////////config info////////////////
		bw.write("---\n");
		bw.write("- config:\n");
		bw.write("    - testset:" + " \"" + fname + "_testset\"\n");
		bw.write("    - variable_binds:\n");
		bw.write("        - responese_file_dir: \"" + Constant.REBASE_PATH
				+ "\"\n");

		// ////////////////testset info///////////////
		for (int j = 0; j < dialTemplates.size(); j++) {
			DialTemplate dialTemplate = dialTemplates.get(j);
			bw.write("\n");
			bw.write("- test:\n");
			bw.write("    - group: \"" + fname + "_gp" + "\"\n");
			if (dialTemplate.getOperateSummary() != null
					&& !dialTemplate.getOperateSummary().equals("")) {
				bw.write("    - name: \"" + dialTemplate.getOperateSummary()
						+ "\"\n");
			} else {
				bw.write("    - name: \"\"\n");
			}

			bw.write("    - method: \"" + dialTemplate.getMethodType() + "\"\n");
			StringBuilder urlBuilder = new StringBuilder("");
			if (dialTemplate.getOperateBasePath() != null
					&& !dialTemplate.getOperateBasePath().equals("")) {
				urlBuilder.append(dialTemplate.getOperateBasePath());
			}
			urlBuilder.append(dialTemplate.getOperateName() + "?");
			StringBuilder bodyBuilder = new StringBuilder();
			boolean bodyFlag = false;

			// generator rsp/body homedir for each swagger-yaml
			String thisRspHome = Constant.RESPONSE_BASE_PATH + fname + "/";
			String thisBodyHome = Constant.TEMPLATE_BODY_BASE_PATH + fname
					+ "/";
			File file = new File(thisRspHome);
			if (!file.exists() && !file.isDirectory()) {
				file.mkdirs();
			}
			file = new File(thisBodyHome);
			if (!file.exists() && !file.isDirectory()) {
				file.mkdirs();
			}

			for (int i = 0; i < dialTemplate.getParameterInfos().size(); i++) {
				ParameterInfo parameterInfo = dialTemplate.getParameterInfos()
						.get(i);
				if (parameterInfo.getParameterType().equals("query")) {
					urlBuilder.append(parameterInfo.getParameterName()
							+ "=default");
					urlBuilder.append("&");
				}
				if (parameterInfo.getParameterType().equals("body")) {
					if (!parameterInfo.getParameterBody().equals("")) {
						bodyFlag = true;
						String bName = parameterInfo.getParameterName() + "_"
								+ Integer.toString(j) + ".json";
						String bodyPath = thisBodyHome + bName;
						bodyBuilder.append(Constant.BODY_PATH + fname + "/"
								+ bName);
						BufferedWriter bodyWriter = new BufferedWriter(
								new FileWriter(new File(bodyPath)));
						bodyWriter
								.write(JsonFormatUtil
										.jsonFormatter(parameterInfo
												.getParameterBody()));
						bodyWriter.flush();
						bodyWriter.close();
					}
				}
			}

			String url2 = urlBuilder.substring(0, urlBuilder.length() - 1);
			bw.write("    - url: {'template': \"" + url2 + "\" } \n");
			if (bodyFlag) {
				bw.write("    - headers: {Content-Type: application/json}\n");
				bw.write("    - body: {'template': {'file': '"
						+ bodyBuilder.toString() + "'}}\n");
			}
			// ///////////////////response Info//////////////////// here
			if (dialTemplate.getResponseInfos() != null
					&& dialTemplate.getResponseInfos().size() > 0) {
				String api_path = dialTemplate.getOperateName().replace('/',
						'_');
				String resPath = api_path.substring(1, api_path.length()) + "_"
						+ dialTemplate.getMethodType() + ".json";

				BufferedWriter resWriter = new BufferedWriter(new FileWriter(
						new File(thisRspHome + resPath)));
				List<ResponseInfo> responseInfos = dialTemplate
						.getResponseInfos();
				String resInfo = toResJson(responseInfos);
				resWriter.write(JsonFormatUtil.jsonFormatter(resInfo));
				resWriter.flush();
				resWriter.close();
				bw.write("    - response_path: $responese_file_dir/" + fname
						+ "/" + resPath + "\n");
			}
			bw.flush();
		}

		bw.flush();
		bw.close();

	}

	private String getFname() {
		String fname = "dialTestdd";
		String location = this.url.replaceAll("\\\\", "/");
		String filenanme = location.substring(location.lastIndexOf("/") + 1);
		fname = filenanme.substring(0, filenanme.lastIndexOf("."));
		return fname;
	}

	private String toResJson(List<ResponseInfo> responseInfos) {
		StringBuilder resBuilder = new StringBuilder("[");
		for (ResponseInfo responseInfo : responseInfos) {
			resBuilder.append("{");
			resBuilder.append("\"responseName\":").append(
					"\"" + responseInfo.getResponseName() + "\",");
			resBuilder.append("\"responseSummary\":").append(
					"\"" + responseInfo.getResponseSummary() + "\",");
			resBuilder.append("\"responseType\":").append(
					"\"" + responseInfo.getResponseType() + "\",");
			if (responseInfo.getResponesbody().equals("")) {
				resBuilder.append("\"responesbody\":").append("\"\"");
			} else {
				resBuilder.append("\"responesbody\":").append(
						responseInfo.getResponesbody());
			}
			resBuilder.append("},");
		}
		String result = resBuilder.substring(0, resBuilder.length() - 1) + "]";
		return result;
	}

}
