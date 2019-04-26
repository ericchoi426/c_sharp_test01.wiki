C# 문자열에서 숫자만 추출하는 방법 : 
string strTarget = "124,560원 (재고 없음)"; 
string strTmp = Regex.Replace(strTarget, @"\D", ""); 
int nTmp = int.Parse(strTmp);
