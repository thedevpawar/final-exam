
data class Student(val name: String, val percentage: Double)

fun main() {
    val students = listOf(
        Student("Asha", 82.5),
        Student("Ravi", 35.0),
        Student("Meena", 67.0),
        Student("John", 48.5)
    )

    // (a) Passed students
    println("Passed Students:")
    println(students.filter { it.percentage >= 40 }.map { it.name })

    // (b) Sort in descending order
    println("Sorted Students:")
    students.sortedByDescending { it.percentage }.forEach {
        println(it.name)
    }

    // (c) Average percentage
    val avg = students.map { it.percentage }.average()
    println("Average: $avg")

    // (d) Group into Pass and Fail
    val groups = students.groupBy {
        if (it.percentage >= 40) "Pass" else "Fail"
    }

    println("Pass: ${groups["Pass"]?.size}")
    println("Fail: ${groups["Fail"]?.size}")
}
