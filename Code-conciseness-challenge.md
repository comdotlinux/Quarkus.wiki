# Challenge (Basically for Java 8 and above) but could be in other languages as well.
## _**This is now Over Eduard and Jonas are the winners. (See the page [Challenge-Result]**_(https://github.com/gurukulkarni/Quarkus/wiki/Challenge-Result) for the answers)
Answers should be submitted Using [![Gitter](https://badges.gitter.im/QuarkusMeetup/community.svg)](https://gitter.im/QuarkusMeetup/community?utm_source=badge&utm_medium=badge&utm_campaign=pr-badge) Or 
[![Slack](https://img.shields.io/badge/chat-on%20slack-blue)](https://join.slack.com/t/idnowmeetups/shared_invite/enQtODQyMTY4MzcyMTc2LTBiY2Y3ZGFlNjNmYzcyMDZjYjNiMDI0MzQwMTY2ZjA2MDNlNTMwOTU2N2Q4MDNmMDYzNTc5NGFhYjJmMmVkYjI)

If we have a winner we will announce after the meetup, or on Friday

## Given a List of Persons, create 2 methods / functions which return:
1. A Map of Ages with Set of names (so no duplicate names)
1. A Map of Names with Set of ages (no duplicate ages)

### Goal Get the output with minimum lines of code and max line length of 120


Java Boilerplate Code 
```import java.util.Arrays;
import java.util.List;
import java.util.Map;
import java.util.Set;
import static java.util.Collections.emptyMap;
import static java.util.stream.Collectors.*;

class Person {
	private int age;
	private String name;

	public int getAge() {
		return age;
	}

	public String getName() {
		return name;
	}

	public static Person of(String name, int age) {
		return new Person(age,name);
	}

	private Person(int age, String name) {
		this.age = age;
		this.name = name;
	}
}
class Question {
	static List<Person> somePersons() {
		return Arrays.asList(Person.of("John", 15),
				Person.of("Jane", 20),
				Person.of("Bob", 23),
				Person.of("Charlie", 30),
				Person.of("Dave", 50),
				Person.of("Json", 14),
				Person.of("Taylor", 14),
				Person.of("Dennis", 50),
				Person.of("Brian", 50),
				Person.of("Dorian", 23),
				Person.of("Julian", 27),
				Person.of("Json", 14),
				Person.of("Donna", 25),
				Person.of("Maria", 21),
				Person.of("Dave", 50),
				Person.of("Sara", 50),
				Person.of("Charlie", 50),
				Person.of("Bob", 50),
				Person.of("Martin", 25),
				Person.of("Trisha", 50),
				Person.of("Donna", 25),
				Person.of("Adam", 50),
				Person.of("Sebastian", 50),
				Person.of("Markus", 25),
				Person.of("Jane", 21));
	}

	public static void main(String[] args) {
		Map<Integer, Set<String>> personsGroupedByAgeShowingNames = personsGroupedByAgeShowingNames(somePersons());
		Map<String, Set<Integer>> personsGroupedByNameShowingAges = personsGroupedByNameShowingAges(somePersons());

		System.out.println(personsGroupedByAgeShowingNames);
		System.out.println(personsGroupedByNameShowingAges);

		int personsGroupedByAgeShowingNamesSize = personsGroupedByAgeShowingNames.size();
		if (personsGroupedByAgeShowingNamesSize != 9) {
			System.out.println(String.format("Expected personsGroupedByAgeShowingNames size to be %d but was %d", 9, personsGroupedByAgeShowingNamesSize));
			System.exit(9);
		}

		int personsGroupedByNameShowingAgesSize = personsGroupedByNameShowingAges.size();
		if (personsGroupedByNameShowingAgesSize != 19) {
			System.out.println(String.format("Expected personsGroupedByNameShowingAges size to be %d but was %d", 19, personsGroupedByNameShowingAgesSize));
			System.exit(19);
		}
	}

        //Implementation Required
	static Map<Integer, Set<String>> personsGroupedByAgeShowingNames(List<Person> persons) {
		return emptyMap();
	}

        //Implementation Required
	static Map<String, Set<Integer>> personsGroupedByNameShowingAges(List<Person> persons) {
		return emptyMap();
	}
}
```

Expected Output : 
* Map of Integer to a Set of String
    * `{50=[Adam, Brian, Bob, Dennis, Charlie, Sara, Dave, Trisha, Sebastian], 20=[Jane], 21=[Maria, Jane], 23=[Bob, Dorian], 25=[Donna, Martin, Markus], 27=[Julian], 14=[Taylor, Json], 30=[Charlie], 15=[John]}` 
* Map of String to Set of Integers
    * `{Donna=[25], Taylor=[14], Dennis=[50], John=[15], Martin=[25], Json=[14], Dave=[50], Jane=[20, 21], Trisha=[50], Adam=[50], Brian=[50], Dorian=[23], Bob=[50, 23], Charlie=[50, 30], Markus=[25], Sara=[50], Maria=[21], Sebastian=[50], Julian=[27]}`
