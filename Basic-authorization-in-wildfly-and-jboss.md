1. standalone.xml changes:

<security-domain name="my-basicauth" cache-type="default">
             <authentication>
                 <login-module code="org.jboss.security.auth.spi.UsersRolesLoginModule" flag="required">
                     <module-option name="usersProperties" value="/location/wildfly-10.1.0.Final/standalone/configuration/user-mappings-rest.properties"/>
                    <module-option name="rolesProperties" value="/location/wildfly-10.1.0.Final/standalone/configuration/role-mappings-rest.properties"/>
                     <module-option name="hashAlgorithm" value="SHA-256"/>
                    <module-option name="hashEncoding" value="base64"/>
                 </login-module>
             </authentication>
         </security-domain>

2. Ensure user-mappings-rest.properties contains the user names you wish to support. The password is specified as a SHA-256 hash encoded in Base64 (because that is what is configured in the security domain above.)

     my-api-readonly=SDAKJFHSKADJFSKDFHKJASDHFKJASDHFKASJDFHASKDJFH
     my-api-readwrite=sadfkjhsadfjkhaskdfjhaksjdfhaksjdfhkasjdfhf

3. Ensure role-mappings-rest.properties contains the roles each user should be granted:

     my-api-readonly=my-api-read,app-read
     my-api-readwrite=my-api-read,my-api-write,app-read
4. Restart Wildfly.

1. Specify your webapp will use basic-auth in web.xml:

     <login-config>
        <auth-method>BASIC</auth-method>
        <realm-name>My App API</realm-name>
   </login-config>


2. Specify the security domain in jboss-web.xml. Domain name must match standalone.xml.

      <jboss-web>
        <security-domain>java:/jaas/my-basicauth</security-domain>
     </jboss-web>

 3. Specify the user roles your application uses in web.xml. These must match the roles granted to a user in role-mappings-rest.properties above.
     <security-role>
        <description>MY-API Read Role</description>
        <role-name>my-api-read</role-name>
    </security-role>
    <security-role>
        <description>MY-API Write Role</description>
        <role-name>my-api-write</role-name>
    </security-role>

4. Specify one or more security constraints in web.xml to require authentication and authorization for one or more URLs: 

    <security-constraint>
        <web-resource-collection>
            <web-resource-name>MY-API Services</web-resource-name>
            <url-pattern>/api/*</url-pattern>
            <http-method>GET</http-method>
            <http-method>PUT</http-method>
            <http-method>POST</http-method>
            <http-method>DELETE</http-method>
        </web-resource-collection>
        <auth-constraint>
            <role-name>my-api-read</role-name>
            <role-name>my-api-write</role-name>
        </auth-constraint>
    </security-constraint>

5. Use the security roles to restrict access (example here, declaratively):

    @Override
    @RolesAllowed({ "my-api-write" })
    public ClassDTO create(...) {..}