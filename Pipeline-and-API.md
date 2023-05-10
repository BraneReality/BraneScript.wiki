As of now the bare minimum pipeline for loading a script and calling functions from it is as follows:
```cpp
#include "script.h"
#include "scriptRuntime.h"
#include "staticAnalysis/constexprEvaluator.h"
#include "staticAnalysis/staticAnalyzer.h"

using namespace BraneScript;

int main()
{
    /*The static analyzer is what checks the code for errors and reports them if found, 
     *it also creates the document context we generate the intermediate script from
     */
    std::string testString = R"(
    export as "tests"
    {
        int add(int a, int b)
        {
           return a + b;
        }
    }
    ");
    StaticAnalyzer analyzer;
    analyzer.load("test", testString);
    analyzer.validate("test");

    //Check to see if any errors were generated, if there were, print them and return with an error.
    if(!analyzer.getCtx("test")->errors.empty())
    {
        for(auto& error : analyzer.getCtx("test")->errors)
            std::cerr << "(" << error.range.start.line << ", " << error.range.start.charPos << ") " << error.message << std::endl;
        return 1
    }

    llvm::LLVMContext ctx;
    auto ir = analyzer.getCtx("test")->scriptContext->compile(&ctx);

    ScriptRuntime rt;
    Script* testScript = rt.loadScript(ir);
    assert(testScript);

    auto add = testScript->getFunction<int, int, int>("tests::add");
    if(!add)
    {
        std::cerr << "Could not find test function!" << std::endl;
        return 1;
    }
    std::cout << "Test function returned: " << add(2, 2) << std::endl;
    return 0;
}
```