We use Eclipse as the base platform but also as the IDE to develop new code.

After you have cloned the repository you can import and run the product in the following way:
1. Import all projects into your workspace
2. open `releng/org.eclipse.chemclipse.targetplatform/org.eclipse.chemclipse.targetplatform.target` target and wait until it is resolved and set it as a target platform
3. To keep code consistent and easy to review please use our [formatter and code templates](https://github.com/eclipse/chemclipse/tree/develop/chemclipse/releng/org.eclipse.chemclipse.utils/codestyles)
4. start the product `products/org.eclipse.chemclipse.rcp.compilation.community.product/chemclipse.compilation.community.product`
5. if there are any questions you can contact the project developers via the [project's "dev" list](https://dev.eclipse.org/mailman/listinfo/chemclipse-dev)