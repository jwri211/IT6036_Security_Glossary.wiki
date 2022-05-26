### IT6036 Written Assessment - Security Glossary

## Team Wellington:
Brayden Dawson, 
Juan Miguel Brocca Magallanes, 
Leone Krauze, 
Dwain Matthew Aiolupotea, 
John Wright

***
***



### Leone's Definitions:

Definitions from categories:

1)General security terms:

Access control:  
Access control is a very important component of data security. Access control decides who is allowed to have access to use company information and resources. It ensures that users are indeed who they claim to be by using authorization and authentication, this could be through passwords or personal identity numbers. By doing this it also ensures that the right users have the correct access to the company data. This minimizes risks involved for the business / organization. 

There are 2 types of access control: Physical and Logical. Physical access control limits access to campuses, different buildings, and different rooms. Logical access control limits connections to computer networks, system files and data.     – Information from Tech Target.

_An example of access control is any scenario where a company gives a third party contractor access to their network to carry out their work. In 2014 American retailer Target was the the subject of a massive data breach that exploited the fact that an air conditioning company they contracted with was given more network access than they needed to just maintain the air conditioning units. - **John W**_

2)Security Aims and Principals:

Confidentiality:  
This security principle states that only the intended sender and receiver should have access to messages. If any other users gain access to those messages, the confidentiality will be compromised. In other words, confidentiality determines the secrecy of the information asset. When it comes to confidentiality, managers determine the level of access in terms of how and where the data and information can be accessed. An example includes keeping usernames and passwords protected from possible attackers that try to breach confidentiality.

_An example of confidentiality would be when you log in to a online banking application, you would be asked for a username and password. Sometimes you would need to have an input code that is sent to you which is a two-factor authentication process. Comment by Dwain Aiolupotea_ 

3)Security Mechanisms:

Notarization:  
This security mechanism involves the use of a trusted third party in communication. This makes them act as a mediator between the sender user and the receiver user. This reduces any chance of conflict between the sender and the receiver. The mediator does keep a record of all the information exchanged between the sender and the receiver for any deniability from the sender or receiver. 

_"A digital certificate can be used to confirm the identity of a particular Notary. With this technology combined with encryption, you can make important documents tamper-proof."_  **-Brayden Dawson**

4)General security term:

Vulnerability:
In technical terms vulnerability is the susceptibility of a system to attack. This means that vulnerability can be measured as how hard it would be for someone to hack into your system. If your system security is weak, it causes a weakness in your computer and data as it can be exploited by an attacker.  For example, if you do not have the right security and anti-malware apps and you click on link from a compromised website or you might download an infected file. 

_Vulnerabilities are not just technical - human factor accounts for an enormous amount of security issues because hackers will use social engineering to gain access to a system. They may impersonate, deceive and trick people into unwittingly helping them! To counter this, training staff on security threats is a must. In fact, the [GDPR](https://advisera.com/eugdpracademy/gdpr/data-protection-by-design-and-by-default/) makes it a requirement for employees working with sensitive data to be aware of the risks. **- John W**_


5)General security term:

Threat:
A threat can be defined as any event or circumstance that has the potential to negatively affect your organization. This can include organizational assets, individuals, or other organizations. This can be through unauthorized access, destruction of any data/systems, disclosure, and modification of information.  Proper security needs to be enforced on your systems and data to ensure no threats can occur. It is important to know that threats can come from trusted users and from unknown sources. 


***


### Brayden's Definitions

**1) Accountability** (Security Aim)

The accountability of a system is its ability to hold an end client accountable for its actions. This becomes useful for incident tracking and reporting, which can later help with any investigations of security breaches if they happen.

It can also be seen as the aim and ability in which a company or program can demonstrate that the handling of the personal data in which they have obtained, is used and held in accordance with relevant laws.

_"This comes in handy with investigations as logged events can prove valuable information when incidents occur. Information is already accurately logged in the system."_  **-Leone Krauze**

**2) Least Privilege** (Security Principle)

An individual client, or user, should only have the ability to access information relevant to their use case.

For an information security system to work, it must know who is allowed to see and do particular things. This means that a system administrator needs to assign access by a person’s job type, and may need to further refine those limits according to organizational separations. 

An individual should be assigned the minimum privileges needed to carry out the individuals responsibilities. If a person’s responsibilities change, so will its privileges.

_No one person should have access to everything. For example, a security guard of a bank, do they need to have access to the bank vault as well? Most likely they will only need access around the bank vault. The bank manager should have access to the bank vault and if the security guard needs access then they would need to ask the bank manager. This makes an attack on the bank much harder as they will have to manipulate both security guard and the manager in order to get access to the bank vault. Don't give attackers the keys to the kingdom by giving them access to everything. Comment by Dwain Aiolupotea._

**3) Defence in Depth** (Security Principle)

This principle can be seen usually as a multi-layered defence approach utilizing multiple forms of defence and authentication. This helps ensure that if one mechanism fails, another can step in immediately to help thwart of an attack.

This is often referred to as the “castle approach” because it mirrors the layered defences of a medieval castle.

**4) Fail securely** (Security Principle)

This principle is all about the handling of system exemptions and failures. When a system fails, it should do so securely. The confidentiality and integrity of a system should remain, even through availability has been lost. An attacker must not be able to access privileged objects during a failure that are normally inaccessible.

A system that reveals certain information about a failure can potentially provide an attacker with the information needed to create an attack.

_For example, when an attacker is trying to use a login page to gain access to a system, the errors that are returned with false log in attempts should not give the attacker any more information than they already have. **- John W**_

**5) Keep security simple** (Security Principle)

When developing security controls for an application or system, care should be taken to avoid the use of very sophisticated architecture. Having mechanisms that are very complex can increase the risk of errors, which in turn can create more potential vulnerabilities for the system.


***


### Dwain's Definitions

**1. General security terms:**

**Security**
According to “Cambridge Dictionary” (n.d.), Security is the “Protection of a person, building, organization, or a country against threats such as crime or attacks by foreign countries.”
For computer security, Pfleeger et al. (2015), claims that, “Computer security is the protection of the items you value, called the assets of a computer or computer system. There are many types of assets, involving hardware, software, data, people, processes, or combinations of these.”

Cambridge Dictionary (n.d.). *Security*. https://dictionary.cambridge.org/dictionary/english/security

Pfleeger, S. L, Pfleefer, C. P, Margulies, J. (2015). *Security in Computing*. Orielly. https://learning.oreilly.com/library/view/security-in-computing/9780134085074/ch01.xhtml#ch01lev1sec1

**2. Security aims:**

**Integrity**
Integrity of data is to preserve the integrity of data or system by making sure that it is precise, correct, consistent and unmodified or changed only by authorized people and authorized processes. This also includes detecting errors and correction of data. It involves making data that is correct that can be trusted and data that hasn’t been altered.
_"An good example of this could be a version control platform like GitHub, where only specific users working on a project can access and apply those changes, letting everyone else know what and when something was changed or updated."_  **-Juanmi Brocca**

**3. Security principles:**

**Minimize Attack Surfaces**
Minimizing the attack surface means to reduce the attack surface areas in an application. Where an attacker has more interaction with an application will make it easier to search for a vulnerability. For example having too many inputs in an application is risky and would require more security.  Getting rid of unused ports or an input type that is not needed in an application helps to eliminate the attack surface area of an application.

_"One of the most impactful ways to reduce an attack surface is by eliminating unnecessary complexity. Complexity is often the result of poor policy management or incomplete information during creation."_  **-Brayden Dawson**

**4. Security mechanisms:**

**Authentication mechanism**
Authentication is to verify the identity of a user or system and if they cannot verify who they say they are then they are imposters. Authentication mechanisms are ways to authenticate the user with a challenge, such as user name and password. There are also several other ways to authenticate the user with multi-factor authentication where the user provides more than one type of credential to get access to the protected asset.
_"I consider the Multi-factor authentication plays a big role here, as that is the last step hackers need in order to retrieve a code sent to the victim´s personal email or mobile Phone number."_  **-Juanmi Brocca**

**5. Security mechanisms:**

**Authorization mechanism**
A security mechanism used to control user access levels to a protected systems resources, like files, services, data and application features. While the user is authorized, a system will confirm an authenticated user’s access and will either refuse or allow access to the protected resource.
_"An example could also be restricting the access to PCs with USB drives, that could copy and paste data into it_  **-Juanmi Brocca**

***


### John's Definitions:

**Don't Trust Services:** (Security Principle)

This principle means that you do not give trust to third party services. These are outside your control, and the quality, motivations, values and practices are unknown. Data that is handled by third party software should be checked for validity, and access of those apps to your system should be as limited as possible.

_For example if you worked for a bank, you wouldn't give all the bank money to an  armored truck driver. You would first verify the armored truck and to check that it wasn't a fake or hijacked by bank robbers. Never trust third party services. Comment by Dwain Aiolupotea:_

**Separation of Duties:** (Security Principle)

By compartmentalizing different areas of security vulnerability, a failure in one area does not mean any others are compromised. Instead of one group being responsible for everything, separate groups overseeing security in different parts of an app adds extra layers of protection

_"This maximizes the security of a system. If one problem can create another problem within your system, a single problem could lead to the downfall of your system/ application."_  **-Leone Krauze**

**Avoid Security by Obscurity:** (Security Principle)

Obscurity is the idea that a threat actor would not know how to access your application because the way to do so is hidden away somehow. It is a way to avoid low threat security issues but is not a reliable security principle.

_"This minimizes risks for all parties involved including data subjects not just your organization."_  **-Leone Krauze**

**Error Handling:** (Security Mechanism)

Errors in an application should be expected and handled in a manner that does not compromise any data security. When an error does happen, the code should not show any private information, or disclose anything that may expose a vulnerability.

_"This protects the rights of all data subjects first handedly."_  **-Leone Krauze**

**Encryption:** (Security Mechanism)

This is the technique of changing data temporarily into a format that cannot be read by an outside party. Decryption is the method of turning encrypted data back into its original state. Encryption is a powerful tool in protecting sensitive data like passwords, and securing communications like emails.

_"As a connection between a website and a browser is established, the messages and data sent and received can travel vast physical distances and pass through many machines on the way. Encryption is intended to prevent anyone between the sender and receiver from accessing the data being sent."_  -**Brayden Dawson**

***

### Juan's Definitions:

**Logging:**
A security log keeps a digital record of all your server activity and can provide an IT security admin a centralized view to better log and track who has made what changes, as well as if there are any issues with the data. GitHub is a perfect example of this.
Another example could be any activity in your environment, from emails to logins to firewall updates, is considered a security event. All of these events are (or should be), logged in order to keep tabs on everything that is happening your technology landscape.

**Availability (Security Aim):**
Data availability means that information is accessible to authorized users. It provides an assurance that your system and data can be accessed by authenticated users whenever they’re needed. Similar to confidentiality and integrity, availability also holds great value.
Availability is typically associated with reliability and system uptime, which can be impacted by non-malicious issues like hardware failures, unscheduled software downtime, and human error, or malicious issues like cyberattacks and insider threats.

**Authentication:**
In security, authentication is the process of verifying whether someone (or something) is, in fact, who (or what) it is declared to be. 
Whether you are logging into your computer system at the office, checking your account balance on your bank website, or visiting your favorite social media feeds, the process of authentication helps these sites determine that you are the correct person trying to gain access.

**Data Validation:**
This refers to the process of ensuring the accuracy and quality of data. It is implemented by building several checks into a system or report to ensure the logical consistency of input and stored data.
In automated systems, data is entered with minimal or no human supervision. Therefore, it is necessary to ensure that the data that enters the system is correct and meets the desired quality standards.

**Session Management:**
Is the process of securing multiple requests to a service from the same user or entity. In many cases, a session is initialized by authenticating a user or entity with factors such as a password. Once the user is authenticated, subsequent requests authenticate the session as opposed to the user themselves.
