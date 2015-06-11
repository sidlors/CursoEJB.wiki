#Resumen de Anotaciones



|  Name | Use   | Documentation  |
|---|---|---|
|  @Stateless |Specifies that a given ejb class is a stateless session bean.<br/> Attributes:<br/> * name - Used to specify name of the session bean. <br/> * mappedName - Used to specify the JNDI name of the session bean.<br/> * description - Used to provide description of the session bean.   | [Documentation](http://docs.oracle.com/javaee/6/api/javax/ejb/Stateless.html)  |
|@Stateful   |Specifies that a given ejb class is a stateful session bean.<br/>Attributes<br/>name - Used to specify name of the session bean.<br/>mappedName - Used to specify the JNDI name of the session bean.<br/>description - Used to provide description of the session bean.   | [Documentation](http://docs.oracle.com/javaee/6/api/javax/ejb/Stateful.html)  |
| @EJB  |Used to specify or inject a dependency as ejb instance into another ejb.<br/>Attributes<br/>name - Used to specify name which will be used to locate the referenced bean in environment.<br/>beanInterface - Used to specify the interface type of the referenced bean.<br/>beanName - Used to provide name of the referenced bean.<br/>mappedName - Used to specify the JNDI name of the referenced bean.<br/>description - Used to provide description of the referenced bean.   | [Documentation](http://docs.oracle.com/javaee/6/api/javax/ejb/EJB.html)|





___________________________________________

<table class="table table-bordered"
style="border: 1px solid rgb(221, 221, 221); border-collapse: collapse; border-spacing: 0px; max-width: 100%; margin-bottom: 20px; color: rgb(49, 49, 49); font-family: 'Open Sans',Arial,sans-serif; font-size: 14px; font-style: normal; font-variant: normal; font-weight: normal; letter-spacing: normal; line-height: 22px; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 1; word-spacing: 0px; background-color: transparent; width: 636px; height: 2679px;">
<tbody style="">
<tr style="">
<th
style="border: 1px solid rgb(221, 221, 221); padding: 8px; background: rgb(238, 238, 238) none repeat scroll 0%; text-align: left; line-height: 1.42857; vertical-align: top; width: 87px; -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">Sr.
No.</th>
<th
style="border: 1px solid rgb(221, 221, 221); padding: 8px; background: rgb(238, 238, 238) none repeat scroll 0%; text-align: left; line-height: 1.42857; vertical-align: top; -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial; width: 150px;">Name</th>
<th
style="border: 1px solid rgb(221, 221, 221); padding: 8px; background: rgb(238, 238, 238) none repeat scroll 0%; text-align: left; line-height: 1.42857; vertical-align: top; -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial; width: 353px;">Description</th>
</tr>
<tr>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 87px;">1</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 150px;">@Stateless</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 353px;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;">Specifies
that a given ejb class is a stateless session bean.</p>
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b>Attributes</b></p>
<ul class="list" style="">
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">name</b><span class="Apple-converted-space">&nbsp;</span>-
Used to specify name of the session bean.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">mappedName</b><span class="Apple-converted-space">&nbsp;</span>-
Used to specify the JNDI name of the session bean.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">description</b><span class="Apple-converted-space">&nbsp;</span>-
Used to provide description of the session bean.</p>
</li>
</ul>
</td>
</tr>
<tr style="">
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 87px;">2</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 150px;">@Stateful</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 353px;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;">Specifies
that a given ejb class is a stateful session bean.</p>
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">Attributes</b></p>
<ul class="list" style="">
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">name</b><span class="Apple-converted-space">&nbsp;</span>-
Used to specify name of the session bean.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">mappedName</b><span class="Apple-converted-space">&nbsp;</span>-
Used to specify the JNDI name of the session bean.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">description</b><span class="Apple-converted-space">&nbsp;</span>-
Used to provide description of the session bean.</p>
</li>
</ul>
</td>
</tr>
<tr style="">
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 87px;">3</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 150px;">@MessageDrivenBean</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 353px;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;">Specifies
that a given ejb class is a message driven bean.</p>
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">Attributes</b></p>
<ul class="list" style="">
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">name</b><span class="Apple-converted-space">&nbsp;</span>-
Used to specify name of the message driven bean.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">messageListenerInterface</b><span
class="Apple-converted-space">&nbsp;</span>- Used to specify message
listener interface for the message driven bean.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">activationConfig</b><span class="Apple-converted-space">&nbsp;</span>-
Used to specify the configuration details of the message-driven bean in
operational environment of the message driven bean.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">mappedName</b><span class="Apple-converted-space">&nbsp;</span>-
Used to specify the JNDI name of the session bean.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">description</b><span class="Apple-converted-space">&nbsp;</span>-
Used to provide description of the session bean.</p>
</li>
</ul>
</td>
</tr>
<tr style="">
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 87px;">4</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 150px;">@EJB</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 353px;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;">Used
to specify or inject a dependency as ejb instance into another ejb.</p>
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">Attributes</b></p>
<ul class="list" style="">
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">name</b><span class="Apple-converted-space">&nbsp;</span>-
Used to specify name which will be used to locate the referenced bean
in environment.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">beanInterface</b><span class="Apple-converted-space">&nbsp;</span>-
Used to specify the interface type of the referenced bean.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">beanName</b><span class="Apple-converted-space">&nbsp;</span>-
Used to provide name of the referenced bean.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">mappedName</b><span class="Apple-converted-space">&nbsp;</span>-
Used to specify the JNDI name of the referenced bean.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">description</b><span class="Apple-converted-space">&nbsp;</span>-
Used to provide description of the referenced bean.</p>
</li>
</ul>
</td>
</tr>
<tr style="">
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 87px;">5</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 150px;">@Local</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 353px;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;">Used
to specify Local interface(s) of a session bean. This local interface
states the business methods of the session bean (which can be stateless
or stateful).</p>
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;">This
interface is used to expose the business methods to local clients which
are running in same deployment/application as EJB.</p>
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">Attributes</b></p>
<ul class="list" style="">
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">value</b><span class="Apple-converted-space">&nbsp;</span>-
Used to specify the list of local interfaces as an array of interfaces.</p>
</li>
</ul>
</td>
</tr>
<tr style="">
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 87px;">6</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 150px;">@Remote</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 353px;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;">Used
to specify Remote interface(s) of a session bean. This remote interface
states the business methods of the session bean (which can be stateless
or stateful).</p>
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;">This
interface is used to expose the business methods to remote clients
which are running in different deployment/application as EJB.</p>
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">Attributes</b></p>
<ul class="list" style="">
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">value</b><span class="Apple-converted-space">&nbsp;</span>-
Used to specify the list of remote interfaces as an array of interfaces.</p>
</li>
</ul>
</td>
</tr>
<tr style="">
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 87px;">7</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 150px;">@ActivationConfigProperty</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 353px;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;">Used
to specify properties required for a message driven bean. For example
end point, destination, message selector etc.</p>
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;">This
annotation is passed as a parameter to activationConfig attribute of
@MessageDrivenBean annotation.</p>
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">Attributes</b></p>
<ul class="list" style="">
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">propertyName<span class="Apple-converted-space">&nbsp;</span></b>-
name of the property.</p>
</li>
<li
style="padding: 0px 0px 0px 19px; background: transparent url(http://cdn.tutorialspoint.com/images/icon-bullet.png) no-repeat scroll 0px 4px; line-height: 24px; margin-bottom: 5px; list-style-type: none; list-style-image: none; list-style-position: outside; color: rgb(0, 0, 0); -moz-background-clip: -moz-initial; -moz-background-origin: -moz-initial; -moz-background-inline-policy: -moz-initial;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;"><b
style="">propertyValue<span class="Apple-converted-space">&nbsp;</span></b>-
value of the property.</p>
</li>
</ul>
</td>
</tr>
<tr style="">
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 87px;">8</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 150px;">@PostActivate</td>
<td
style="border: 1px solid rgb(221, 221, 221); padding: 8px; line-height: 1.42857; vertical-align: top; width: 353px;">
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;">Used
to specify callback method of ejb lifecycle. This method will be called
when EJB container just activated/reactivated the bean instance.</p>
<p
style="margin: 0em 0.2em 1em; padding: 0px; color: rgb(0, 0, 0); line-height: 24px; text-align: justify;">This
interface is used to expose the business methods to local clients which
are running in same deployment/application as EJB.</p>
</td>
</tr>
</tbody>
</table>