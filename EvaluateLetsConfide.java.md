```
package org.eval.letsconfide;

import org.letsconfide.*;
import org.letsconfide.config.ConfigParser;
import org.letsconfide.platform.tpm.TPMDeviceFactory;
import java.io.*;
import java.sql.SQLException;
import java.util.Arrays;

/**
 * A standalone program to evaluates LetsConfide by simulating a database login.
 */
public class EvaluateLetsConfide
{
    // This key selects database username from LetsConfide.
    private static final String DB_USERNAME_KEY = "dbUsername";
    // This key selects database password from LetsConfide.
    private static final String DB_PASSWORD_KEY = "dbPassword";
    // Facade for accessing LetsConfide services (can be  a long-lived object).
    private final SensitiveDataManager dataManager;

    // Application entrypoint.
    public static void main(String[] args) throws IOException, SQLException
    {
        new EvaluateLetsConfide(new File(args[0])).init();
    }

    public EvaluateLetsConfide(File yamlFile) throws IOException
    {
        // Parse the input file, this returns a SensitiveDataManager.
        dataManager = new ConfigParser().parse(yamlFile, TPMDeviceFactory.PLATFORM_INSTANCE);
    }

    public void init() throws SQLException
    {
        // Initializing a session is expensive in terms of time and TPM resource usage.
        try(SensitiveDataManager.DataAccessSession session = dataManager.startDataAccessSession())
        {
             // When a session is open the ephemeral data-encryption-key is decrypted in memory.
            // this make subsequent operations faster. However, data is vulnerable as heap dump 
            // can reveal the key and the data being encrypted. 
            initDatabase(new String(session.decrypt(DB_USERNAME_KEY)), session.decrypt(DB_PASSWORD_KEY));

        }
    }

    /**
     * Simulates connecting to a database.
     * @param userName Database username
     * @param password Database password
     */
    private void initDatabase(String userName, char[] password) throws SQLException
    {
        // Simulates database login
        if(!("dbuser1".equals(userName)&& Arrays.equals("WDxb5msP*MFbFbyQ".toCharArray(), password)))
        {
            System.out.println("Username: "+userName+" password "+new String(password));
            throw new SQLException("The supplied database credentials are invalid!");
        }
        System.out.println("Database login OK");
    }

}
```