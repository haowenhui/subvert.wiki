# **这是一遍测试文档的标题**

***
这个一个换行符
`echo 123`

`
public function addBalanceAsyncTask($data) {
		# 定义异步任务的型
		$this->_rule = array(
			array('tc_code', 'require' , PARAMS_ERROR, MUST_CHECK),					#  用户编码				* 必须字段
			array('oc_code', 'require' , PARAMS_ERROR, MUST_CHECK),					#  订单编码				* 必须字段
			array('operator_uc_code', 'require' , PARAMS_ERROR, MUST_CHECK),	    #  操作者用户编码		* 必须字段
			array('operator_ip_addr', 'require' , PARAMS_ERROR, MUST_CHECK),		#  操作者ip地址			* 必须字段
			array('money', 'require' , PARAMS_ERROR, MUST_CHECK),					#  增加的金额			* 必须字段
			array('type', 'require' , PARAMS_ERROR, MUST_CHECK),					#  操作类型(参考常量表) * 必须字段
			array('remark', 'require' , PARAMS_ERROR, ISSET_CHECK),					#  备注信息				  非必须
		);
		
		if(!$this->checkInput($this->_rule, $data)) # 自动校验
			return $this->res($this->getErrorField(),$this->getCheckError());

		$api = $this->parseApiName($data['type']);
		if($api === false) {
			return $this->res('', 2524);
		}
		$taskData = array(
			'unique_str' => $data['oc_code'],
			'params' => json_encode($data),
			'api' => $api,
			'type' => $data['type'],
			'run_time' => NOW_TIME,
			'allow_err_num' => 0,
		);
		
		$task = $this->invoke('Com.Crontab.Scan.Create.addTask', $taskData);
		
		if($task['status'] !== 0) {
			return $this->res('', $task['status']);
		}

		return $this->res($task['response']);

	}
`