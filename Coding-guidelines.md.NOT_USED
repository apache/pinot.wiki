## Code formatting


*   Use standard LinkedIn code style in eclipse/idea to format the code. TODO: commit the checkstyle plugin into code.

## Dependencies between various modules

The dependencies between the modules are set up in pom.xml automatically. Please don't add dependency between modules without discussing with the team.

*   pinot-util and pinot-common form the leaf of the dependency tree. They should not depend on any other pinot module. Other modules (apart from pinot-api) can depend on these modules.
*   pinot-api is also another leaf but it is supposed to be used by clients and must rarely change. No pinot module should depend on this modules
*   pinot-controller, pinot-server, pinot-broker are component level modules and there should be no cross dependency between them
*   pinot-core is where most of the index related code exists. pinot-server will depend on pinot-core indirectly. There will be some interfaces in common that will be implemented in pinot-core and initialized in pinot-server at runtime
*   pinot-transport is something that will be shared between pinot-broker and pinot-server.

### License header

We need to have Apache License in each and every time. Please run mvn license:format command to verify that all new files added by you have the license header.

</div>

### Setup: IntelliJ

Nothing to do, it's a standard Maven project.

### Setup: Eclipse

Install the M2Eclipse plugin: [http://eclipse.org/m2e/](http://eclipse.org/m2e/) or do mvn eclipse:eclipse. You'll need to change the M2_REPOSITORY variable in Eclipse.

## Templates
### IntelliJ code generation templates
You can set these up by going to Code > Generate and adding these templates as necessary
#### Equals template
```
#parse("equalsHelper.vm")
public boolean equals(##
#if ($settings.generateFinalParameters)
  final ##
#end
Object $paramName){
  if (EqualityUtils.isSameReference(this, $paramName)) {
    return true;
  }

  if (EqualityUtils.isNullOrNotSameClass(this, $paramName)) {
    return false;
  }

  $class.name ${classInstanceName} = ($class.name) $paramName;

  #if($superHasEquals)
    return super.equals(${classInstanceName}) &&
  #else
    return
  #end
  #foreach($field in $fields)
    EqualityUtils.isEqual($field.accessor, ${classInstanceName}.$field.accessor)#if( $foreach.hasNext) &&#end
  #end
    ;
}
```

#### HashCode template
```
public int hashCode() {
  #if($superHasHashCode)
  int result = EqualityUtils.hashCodeOf(super.hashCode());
  #end
  #set($i=0)
  #foreach($field in $fields)
  #if($i==0)
  int result = EqualityUtils.hashCodeOf($field.accessor);
  #else
  result = EqualityUtils.hashCodeOf(result, $field.accessor);
  #end
  #set($i = $i + 1)
  #end
  return result;
}
```
### IntelliJ file templates
You can set these up by going to going into Settings > Editor > File and Code Templates
#### Class
```
/**
 * Copyright (C) 2014-2016 LinkedIn Corp. (pinot-core@linkedin.com)
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *         http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

#if (${PACKAGE_NAME} && ${PACKAGE_NAME} != "")package ${PACKAGE_NAME};#end
#parse("File Header.java")
public class ${NAME} {
}
```