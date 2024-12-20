+ A Java 17 JDK is required
    + You can use [Eclipse Adoptium](https://adoptium.net)
+ You will need maven as a build tool
+ Clone the repository: `git clone -b develop git@github.com:eclipse/chemclipse.git`
+ Build: mvn `mvn -f chemclipse/chemclipse/releng/org.eclipse.chemclipse.aggregator/pom.xml install`
+ Find the compiled product in `chemclipse/chemclipse/products/org.eclipse.chemclipse.rcp.compilation.community.product/target/products`