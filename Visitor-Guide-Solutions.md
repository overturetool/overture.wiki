Exercise 01
---
```java
public class Exercise01Visitor extends AnalysisAdaptor{

	int setEnumSize = -1;
	
	public int exercise01(){
		return setEnumSize;
	}
	
	@Override
	public void caseASetEnumSetExp(ASetEnumSetExp node)
			throws AnalysisException {
		setEnumSize = node.getMembers().size();
	}
}
```