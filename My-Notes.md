Internal notes about the refactor, DO NOT INCLUDE in staged version

On the documentation:
- The change notes. commit messages are in the version that tracks Jon's wiki, https://github.com/kevinsea/Insight-Wiki-Stage
- Is there inconsistent use of database, Database, connection and conn in the examples?  I think sometimes 'Database is used when based on the syntax its a connection.  Clean these up to make examples from different pages to play well together.  (I remember stumbling over this in the early days).  FIXED.  There was a syntax error on Getting-A-Connection and tiny tweaks on some other code to be a bit more consistent.
- Remove the bottom of the page Prev/Next Nav?  E.g.

    [[Auto-Open]] - BACK || NEXT- [[Querying for Objects]]

Other stuff
- Supporting Bug reports.  It would be great to have a sample database.  We could then ask people to submit code that reproduces issues with the sample MSSQL database...it wouldn't cover every issue, but it may be worth a try.
- Repository interfaces.  I've avoided these in the past as I thought they kept you from putting any code in your repo - the lack of code forces legit repo code into the calling code. I'm now realizing these might work well for me as long as I don't use it for the actual repo - they feel better as a Adapter pattern that removes _most_ of the repo code.  I'd like to do a second [[Hello World]] implementation this way when I have a few mins.

RESULT:  The interface still seems too constraining, but way down at the bottom of Interface page Jon talks about Abstract Classes...these are great, and IMHO, should be promoted over interfaces.  When the default implementation does not do the job, its frictionless to roll your own for a single method of the repo.  My implementation for the Hello World repo is:

```C#
	public abstract class AutoBeerRepository
	{
		// Implemented by insight, to set proc use:[Sql("Beer_Insert_p")]
		public abstract void InsertBeer(Beer beer);

		// Implemented by insight, to set proc use: [Sql("Beer_LoadByType_p")]
		public abstract IList<Beer> GetBeerByType(string type);

		//Uncomment for access to the connection - insight will implement
		//public abstract IDbConnection GetConnection();

		public static AutoBeerRepository GetInstance(string connectionString)
		{
			var connection = new SqlConnection(connectionString);

			AutoBeerRepository repo = connection.As<AutoBeerRepository>();
			return repo;
		}
	}
```
