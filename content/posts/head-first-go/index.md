---
title: 'Head First Go'
date: '2026-08-11T18:00:00-04:00'
draft: false
tags: [go, programming, book-review]
---

![Head First Go cover](images/cover.jpg)

Overall, it's what I expect from a Head First book. It was a perfectly
serviceable introduction to the Go programming language. Although it's a Head
First book, I feel like it treated me like an experienced programmer and
didn't waste a lot of time explaining how an `if` expression worked. Unlike
*Head First Kotlin* which never got to a lot of things that it had to toss
into *Ten Brief Topics in the Appendix*, it felt like it covered all the main
topics that needed to be covered to understand Go. It even includes coverage
of automated testing and a couple of chapters on web apps.

The early chapters move quickly past basic syntax to establish Go's core idioms:
multiple return values, explicit pointer dereferencing, and the ever-present
`if err != nil` pattern that defines everyday error handling in the language:

```go
// Chapter 3 introduces functions, pointers, and Go's ubiquitous error handling:
func paintNeeded(width float64, height float64) (float64, error) {
	if width < 0 {
		return 0, fmt.Errorf("a width of %0.2f is invalid", width)
	}
	if height < 0 {
		return 0, fmt.Errorf("a height of %0.2f is invalid", height)
	}
	area := width * height
	return area / 10.0, nil
}

func main() {
	amount, err := paintNeeded(4.2, 3.0)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("%0.2f liters needed\n", amount)
}
```

By the middle of the book, the focus shifts to structs, defined types, and
interfaces. Go's interfaces are satisfied implicitly without an `implements`
keyword, and the book spends adequate time showing how to extract concrete
values back out via type assertions:

```go
// Chapter 11 covers interfaces, implicit satisfaction, and type assertions:
type Player interface {
	Play(track string)
	Stop()
}

type TapePlayer struct {
	Batteries string
}

func (t TapePlayer) Play(track string) {
	fmt.Println("Playing", track)
}

func (t TapePlayer) Stop() {
	fmt.Println("Stopped!")
}

// Any type implementing Play and Stop satisfies Player automatically:
func playList(device Player, songs []string) {
	for _, song := range songs {
		device.Play(song)
	}
	device.Stop()

	// Type assertions safely retrieve concrete implementations:
	if tape, ok := device.(TapePlayer); ok {
		fmt.Println("Tape battery status:", tape.Batteries)
	}
}
```

Rather than ending with isolated language features, the final chapters assemble
everything into full web applications, using standard library `net/http` handlers
along with `html/template` to parse files and inject dynamic data:

```go
// Chapters 15 and 16 wrap up by building web applications using
// standard net/http handlers and html/template rendering:
type Guestbook struct {
	SignatureCount int
	Signatures     []string
}

func viewHandler(writer http.ResponseWriter, request *http.Request) {
	signatures, err := getStrings("signatures.txt")
	if err != nil {
		http.Error(writer, err.Error(), http.StatusInternalServerError)
		return
	}

	html, err := template.ParseFiles("view.html")
	if err != nil {
		http.Error(writer, err.Error(), http.StatusInternalServerError)
		return
	}

	guestbook := Guestbook{
		SignatureCount: len(signatures),
		Signatures:     signatures,
	}

	err = html.Execute(writer, guestbook)
	if err != nil {
		http.Error(writer, err.Error(), http.StatusInternalServerError)
	}
}
```
