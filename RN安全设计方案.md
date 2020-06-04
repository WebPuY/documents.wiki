## 一、网络安全设计
设计要求：
### 1. 支持两种状态：
证书强验证状态：
这个状态不容许抓包。需要和埋入的证书公钥比对。且包含弱校验的规则。

证书弱校验状态：
这个状态容许抓包，但是需要验证下面的case：
* 证书为合法可信证书
* 证书的域名和访问域名一致

### 2. release包只支持强校验状态。判断是特定域名需要和本地证书公钥比对。
### 3. debug包支持通过配置（宏定义或全局配置项），可以支持强校验或弱校验。默认弱校验

伪代码
````
getServerTrustPolicy(host) {
	secury = needSecury(host)
	valid_publicKey = getServerPulicKey();
	if（secury） {
		return securyPolicy(valid_publicKey,validate_chain:true,validate_host:true)
	}
	
	return securyPolicy(validate_chain:true,validate_host:true)
}
needSecury(host) {
	// 非后台服务的host，不做强校验，相当于白名单
	if(!hostIsServerHost(host)) {
		return false;
	}
	
	if（RELEASE） return true;  // release 必强校验
	
	if (DEBUG && SECURY_FLAG) return true; // debug下 如果配置了需要强校验则校验
	
	return false; // 默认不强校验
}

send() {
	host = self.host,
	secury = needSecury(host)
	policy = getServerTrustPolicy(secury)
	manager.severTrustPolicy = policy
}
````

## 二、对称加密方案
设计方案和原则
### 提供统一的对称加密和解密方法,用于本地安全数据加密，key可选，不传则使用默认框架里的秘钥

encode(key,value)
decode(key,value)

**对于对称秘钥保存，对称秘钥分为两部分，key1（128位） + key2（128位），加密时用两份秘钥合并后再做加密**

key1规则为：应用启动后，使用随机数随机生成128位字符，并保存在keychain中，之后如果有这个值就用这个值做为password1。
key2规则为: password2直接固化写入代码中，固化前需要进行一次可逆变换（encode(password)）转换为其他字符再存储，记为encodeKey

最后对称秘钥的key规则为：password+decode(encodeKey)
对称秘钥变化规则为：
将字符使用UTF8编码转换为字节流
对每个字节做一次循环右移
对每个字节用一个表数据做位异或运算
将结果转为16进制的字符串（hexString）
伪代码
````
char changeMap[16] = {'0','9','C',...}	
	
Class ZASecurityModule 
	
{
	
	encode(key=defaultKey,value) {
		aesKey = deTransferKey(key) + getKey1();
		return AES256_CBC_PKCS5Padding_encode(aesKey,value);
	}
	
	decode(key=defaultKey,value) {
		aesKey = deTransferKey(key) + getKey1();
		return AES256_CBC_PKCS5Padding_decode(aesKey,value);
	}
	
	
	transferKey(str) {
		bytes = str.utf8.bytes;
		for(i = 0 , i < bytes.length , i++) {
			index = i % 16;
    		unsigned char p = bytes[i];
    		p = (p << 7 | p >> 1); //公式：循环左移n位： (x>>(N - n) ) | (x<<n)；循环右移n位： (x<<(N - n) ) | (x>>n)。
    		p ^= changeMap[index];
		}
		return hexString(bytes);
	}
	
	deTransferKey(str) {
		bytes = bytesFromHexString(str);
		for(i = 0 , i < bytes.length , i++) {
			index = i % 16;
    		unsigned char p = bytes[i];
			p ^= changeMap[index];
    		p = (p >> 7 | p << 1); //公式：循环左移n位： (x>>(N - n) ) | (x<<n)；循环右移n位： (x<<(N - n) ) | (x>>n)。
		}
		return utf8.string.bytes(bytes);
	}
	
   getKey1() {
   		key1 = getKeyFromKeychain()
   		if(!key1) {
   			key1 = random(128);
   			saveKeyToKeychain(key1);
   		}
   		return key1;
   }
	
	
}
````
## 三、数据缓存方案
### 设计方案和原则
所有cache数据持久化前都做一次加密保存，从持久化获取时做解密操作
cache应该使用两级缓存，一级内存，一级持久化，cache需要采用LRU更新策略。