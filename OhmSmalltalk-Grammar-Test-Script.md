```smalltalk
| shortStream longStream rewriter counter errorCounter classesToTest |
shortStream := (FileDirectory uri: 'fileouts') newFileNamed: 'short.md'.
longStream := (FileDirectory uri: 'fileouts') newFileNamed: 'long.md'.

counter := 0.
errorCounter := 0.

classesToTest := Smalltalk allClasses.
classesToTest := classesToTest sorted: [:a :b | a printString <= b printString].
'Compiling code for every method of every class.'
	displayProgressFrom: 1
	to: classesToTest size
	during: [:classBar |
		classesToTest doWithIndex: [:class :classIndex |
			| methodsToTest |
			methodsToTest := class methodDict values.
			methodsToTest := methodsToTest sorted: [:a :b | a selector <= b selector].
			('Checking ' , class printString , ' for compile errors.')
				displayProgressFrom: 1
				to: methodsToTest size
				during: [:methodBar |
					methodsToTest doWithIndex: [:method :methodIndex |
						| source newSource errorType matchResult selector |
						errorType := #none.
						source := method getSource asString.
						selector := method selector asString.
						matchResult := OhmSmalltalk match: source startingFrom: #MethodDeclaration.
						matchResult failed ifTrue: [errorType := #rewriter].
						errorType == #none ifTrue: [
							| rewriter |
							rewriter := OhmSmalltalk synthesizedAttribute: OhmSourceRewriter new.
							newSource := rewriter value: matchResult.
							[Compiler new parse: newSource in: class notifying: nil]
								ifError: [errorType := #compiler]].
						
						errorType ~= #none ifTrue: [
							longStream
								nextPutAll: '#### `';
								nextPutAll: class printString;
								nextPutAll: ' >> ';
								nextPutAll: selector;
								nextPut: $`; crlf;
								nextPutAll: '```smalltalk';  crlf;
								nextPutAll: source withInternetLineEndings; crlf;
								nextPutAll: '```'; crlf.
							
							errorType == #compiler ifTrue: [
								longStream
									nextPutAll: '##### Rewriter Output'; crlf;
								 	nextPutAll: '```smalltalk'; crlf;
									nextPutAll: newSource withInternetLineEndings; crlf;
									nextPutAll: '```'; crlf].

							longStream
								crlf; nextPutAll: '---'; crlf; crlf.

							errorType == #compiler
								ifTrue: [	shortStream nextPutAll: '[·] ']
								ifFalse: [shortStream nextPutAll: '[C] '].
								
							shortStream
								nextPutAll: class printString;
								nextPutAll: ' >> ';
								nextPutAll: selector; crlf.
							
							errorCounter := errorCounter + 1].
						counter := counter + 1.
						methodBar value: methodIndex]].
			classBar value: classIndex]].
shortStream 
	crlf; nextPutAll: 'Number of Errors: ';
	nextPutAll: errorCounter printString; crlf;
	nextPutAll: 'Total Number of Methods: ';
	nextPutAll: counter printString.
shortStream close.
longStream close.
```