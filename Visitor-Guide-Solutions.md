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

---

Exercise 02
---
```java
public class Exercise02Visitor extends AnalysisAdaptor {

	String defName = "";

	public String exercise02() {
		return defName;
	}

	@Override
	public void defaultPDefinition(PDefinition node) throws AnalysisException {
		defName = node.getName().getName();
	}
}
```