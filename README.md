# CODE-BASE-GENIUS-
import os
import time
from typing import Dict, Any, List

# --- MOCK INFRASTRUCTURE CONFIG ---
REPO_NAME = "mock-log-parser-cli"
MOCK_REPO_PATH = f"./temp_repos/{REPO_NAME}"

MOCK_FILE_CONTENTS = {
    "cli.py": """
import log_parser.core
def main():
    # 1. Setup argument parser
    args = setup_args()
    # 2. Initialize the parser core
    parser = log_parser.core.LogParser(args.config)
    # 3. Process the log file
    with open(args.file) as f:
        for line in f:
            if parser.is_valid(line):
                parsed_data = parser.parse_line(line)
                print(format_output(parsed_data))

def setup_args():
    # Helper to define command line arguments.
    return {'config': 'default', 'file': 'log.txt', 'output': 'json'}
""",
    "log_parser/core.py": """
from .utils import get_timestamp
class LogParser:
    def __init__(self, config):
        self.config = config
    def is_valid(self, line: str) -> bool:
        return 'HTTP' in line
    def parse_line(self, line: str) -> Dict[str, Any]:
        data = {'timestamp_raw': '10/Oct/2025'}
        data['timestamp_iso'] = get_timestamp(data['timestamp_raw']) # Calls utility
        return data

def format_output(data):
    import json
    # Formats the parsed dict into a string/json
    return json.dumps(data)
""",
    "log_parser/utils.py": """
def get_timestamp(time_str: str) -> str:
    # Converts a log time string to ISO format.
    return f"2025-10-20T{time_str.split('/')[1]}:00:00Z"
""",
    "README.md": "# Log Parser CLI\nA command-line utility for parsing web server log files into structured JSON output. Supports configurable patterns and timestamps."
}

def clone_repo(url: str) -> str:
    """Mocks cloning a GitHub repository."""
    print(f"[Utility] Validating and cloning {url}...")
    time.sleep(1)
    if "github.com" not in url:
        raise ValueError("Invalid GitHub URL format.")
    return MOCK_REPO_PATH

def traverse_repo(repo_path: str) -> List[str]:
    """Mocks file-tree generation, ignoring irrelevant directories."""
    print(f"[Utility] Generating file tree for {repo_path}...")
    time.sleep(0.5)
    # File-Tree Generator logic
    return [f for f in MOCK_FILE_CONTENTS.keys() if f not in [".git", "tests/"]]

def read_file(filepath: str) -> str:
    """Mocks reading the content of a file."""
    content = MOCK_FILE_CONTENTS.get(filepath)
    if content is None:
        return "" # Handle files not explicitly mocked
    return content

def parse_source_file(filepath: str) -> Dict[str, Any]:
    """Mocks Tree-sitter parsing and returns structured CCG components."""
    print(f"[Utility] Performing Tree-sitter style parse on {filepath}...")
    time.sleep(0.2)
    
    # Mocking CCG structure based on MOCK_FILE_CONTENTS
    if filepath == "cli.py":
        return {
            "functions": [
                {"name": "main", "calls": ["setup_args", "LogParser.__init__", "is_valid", "parse_line", "format_output"], "type": "entrypoint"},
                {"name": "setup_args", "calls": [], "type": "utility"}
            ],
            "classes": [], "docstring": "CLI entry point and argument handling."
        }
    elif filepath == "log_parser/core.py":
        return {
            "functions": [
                {"name": "format_output", "calls": ["json.dumps"], "type": "helper"}
            ],
            "classes": [
                {"name": "LogParser", "methods": ["__init__", "is_valid", "parse_line"], "imports": ["get_timestamp"], "docstring": "Core log parsing logic."}
            ],
            "docstring": "Core parsing logic and data structures."
        }
    elif filepath == "log_parser/utils.py":
        return {
            "functions": [
                {"name": "get_timestamp", "calls": ["datetime"], "type": "utility"}
            ],
            "classes": [], "docstring": "Time utility functions."
        }
    return {"functions": [], "classes": [], "docstring": ""}

def save_final_doc(filepath: str, content: str):
    """Mocks saving the final documentation."""
    # In a real system:
    # with open(filepath, 'w') as f:
    #     f.write(content)
    print(f"\n[DocGenie] Final documentation saved to {filepath}. Content preview:")
    print("--------------------------------------------------")
    print(content[:500] + "...")
    print("--------------------------------------------------")
import time
import random

def generate_llm_text(prompt: str, task: str) -> str:
    """Mocks a call to the LLM for generation based on the task type."""
    print(f"[LLM] Requesting: {task}")
    time.sleep(random.uniform(0.1, 0.5))

    if "README" in task:
        return "The **Log Parser CLI** is a simple Python utility that converts raw web server logs into clean JSON format. Its customizable pattern matching makes it flexible for integration into log aggregation pipelines."
    
    elif "prose" in task:
        return (
            "The system architecture is divided into three logical layers. The **CLI Layer** (`cli.py`) handles execution and orchestration. The **Core Parsing Layer** (`log_parser/core.py`) contains the central `LogParser` class, which holds the complex regex and validation logic. Finally, the **Utility Layer** (`log_parser/utils.py`) provides common services, such as timestamp conversion. This separation ensures maintainability and clear responsibilities."
        )

    elif "diagram_ccg" in task:
        # Mocking the Mermaid output for the Code Context Graph
        return """
graph TD
    A[cli.py: main()] --> B(LogParser.__init__)
    A --> C(parser.parse_line)
    A --> D(format_output)
    C --> E(log_parser/utils.py: get_timestamp)
    D --> F(json.dumps)
    subgraph Core Layer (log_parser/core.py)
        B
        C
        D
    end
"""
    
    return f"Mock rimport sys
# Set up paths for Jac to find modules. In a Jaseci environment, this is usually handled.
sys.path.append(os.path.join(os.path.dirname(__file__), '..'))

# Mock the Jac runner and the orchestrator walker
def run_jac_server():
    """Mocks an API server receiving a request and starting the Jac workflow."""
    print("--- Codebase Genius API Server Initializing ---")
    
    # Mocking the import and execution of the main Jac walker
    try:
        from jac_agents.code_genius import orchestrate_doc_generation
    except ImportError:
        print("\nERROR: Could not import Jac walker. Ensure Jaseci is set up correctly.")
        return

    # Simulate an incoming HTTP request payload
    MOCK_REQUEST_URL = "https://github.com/example/mock-log-parser-cli"
    
    print(f"\n[HTTP Request Mock] Received request for URL: {MOCK_REQUEST_URL}")
    
    try:
        # 1. Start the Jac orchestrator (Code Genius)
        print("\n--- Starting Code Genius Orchestration ---")
        
        # In a real Jac system, this would be a Jaseci execution command.
        final_doc_path = orchestrate_doc_generation(url=MOCK_REQUEST_URL)
        
        print("\n--- Documentation Generation Request Complete ---")
        
        # The utility function handles printing the final result.
        return f"Documentation generation finished. File path: {final_doc_path}"

    except Exception as e:
        print(f"A critical error occurred: {e}")
        return f"Agent workflow failed: {e}"

if __name__ == "__main__":
    import os
    # Ensure temporary directory exists for simulation
    os.makedirs("./temp_repos/mock-log-parser-cli", exist_ok=True)
    run_jac_server()
    esponse for task: {task}"
# Code Genius (Supervisor) Agent - Orchestrates the entire workflow

architype code_genius: node {
    has repo_url: str;
    has repo_path: str;
    has file_tree: list;
    has readme_summary: str;
    has analysis_results: dict;
    has doc_filepath = "target_repo_documentation.md";
}

walker orchestrate_doc_generation(url: str) {
    # 1. Setup the Code Genius node state
    anchor_node = spawn code_genius(repo_url=url, analysis_results={});
    take anchor_node;
    
    std.log("Phase 1: Validation and Repository Mapping");
    
    # 2. Validation and Mapping (Repo Mapper)
    visit walker::get_map(url=url) by node::repo_mapper with anchor_node;
    
    std.log("File Tree: " + anchor_node.file_tree.to_str());
    std.log("README Summary: " + anchor_node.readme_summary);
    
    # 3. High-Level Planning & Entry Point Prioritization
    main_entry_file = [f for f in anchor_node.file_tree if f == "cli.py"].get(0);
    
    if (main_entry_file) {
        std.log("Phase 2: Focused Analysis on Entry Point: " + main_entry_file);
        
        # 4. Initial Deep Analysis (Code Analyzer)
        visit walker::analyze_module(filepath=main_entry_file, initial_ccg={}) by node::code_analyzer with anchor_node;
        
        # 5. Iterative Analysis (Analyze dependencies in order)
        std.log("Phase 3: Iterative Analysis of Dependencies");
        
        # Dependencies determined from the CCG planning step (hardcoded mock for demonstration)
        dependencies = ["log_parser/core.py", "log_parser/utils.py"];
        
        for dep_file in dependencies {
            std.log("-> Analyzing dependency: " + dep_file);
            # Pass the current CCG data for iterative building
            visit walker::analyze_module(filepath=dep_file, initial_ccg=anchor_node.analysis_results.get("ccg_data")) by node::code_analyzer with anchor_node;
        }

    } else {
        std.log("Warning: No clear entry point found. Analyzing all relevant files.");
    }
    
    # 6. Documentation Generation (DocGenie)
    std.log("Phase 4: Document Generation");
    visit walker::generate_doc(repo_name=anchor_node.repo_url.split('/')[-1]) by node::doc_genie with anchor_node;
    
    return anchor_node.doc_filepath; # Return final path
}
# Repo Mapper Agent - Handles file system operations and initial summarization

import :py: as py_mod from "python_modules.utils";
import :llm: as llm_mod from "python_modules.mock_llm";

walker get_map(url: str) {
    # 1. Clone Repository and validate
    repo_path = py_mod::clone_repo(url=url);
    
    # 2. Traverse (File-Tree Generator logic)
    file_list = py_mod::traverse_repo(repo_path=repo_path);
    
    # 3. Read README content and summarize (README Summarizer logic)
    readme_content = py_mod::read_file(filepath="README.md");
    readme_summary = llm_mod::generate_llm_text(prompt=readme_content, task="Summarize README");
    
    # 4. Update the Supervisor node state
    ret = take here; 
    ret.repo_path = repo_path;
    ret.file_tree = file_list;
    ret.readme_summary = readme_summary;
    
    std.log("Mapper completed. Results updated on supervisor.");
}
# Code Analyzer Agent - Performs deep analysis and builds the Code Context Graph (CCG)

import :py: as py_mod from "python_modules.utils";

walker analyze_module(filepath: str, initial_ccg: dict) {
    
    # 1. Read source code
    source_code = py_mod::read_file(filepath=filepath);
    
    # 2. Parse source using Tree-sitter mock
    parsed_struct = py_mod::parse_source_file(filepath=filepath);
    
    # 3. Build/Update Code Context Graph (CCG)
    ccg_data = initial_ccg;
    
    # Store the file's structured data
    ccg_data[filepath] = {
        "docstring": parsed_struct.get("docstring"),
        "functions": parsed_struct.get("functions"),
        "classes": parsed_struct.get("classes"),
        "imports": parsed_struct.get("imports"),
    };
    
    # 4. Update the Supervisor node with partial results
    ret = take here; 
    
    # Use the CCG data as the main analysis result
    ret.analysis_results["ccg_data"] = ccg_data; 
    
    std.log("Analyzer completed for " + filepath + ". Results updated on supervisor.");
}
# Doc Genie Agent - Assembles partial results into the final Markdown report.

import :py: as py_mod from "python_modules.utils";
import :llm: as llm_mod from "python_modules.mock_llm";

walker generate_doc(repo_name: str) {
    ret = take here; # Get the supervisor node with all results
    
    ccg_data = ret.analysis_results.get("ccg_data");
    readme_summary = ret.readme_summary;
    
    # --- 1. LLM Generation of Explanatory Prose and Diagram ---
    prose_prompt = "Generate high-quality prose explaining the architecture based on this CCG data: " + ccg_data.to_str();
    prose_explanation = llm_mod::generate_llm_text(prompt=prose_prompt, task="Generate architecture prose");
    
    diagram_prompt = "Generate Mermaid/DOT for the CCG graph."
    diagram_code = llm_mod::generate_llm_text(prompt=diagram_prompt, task="Generate diagram_ccg");

    # --- 2. Markdown Assembly ---
    
    markdown_content = "# Codebase Documentation: " + repo_name.upper() + "\n\n";
    markdown_content += "## 1. Project Overview\n\n";
    markdown_content += "### README Summary\n\n";
    markdown_content += readme_summary + "\n\n";
    
    markdown_content += "## 2. System Architecture and Flow\n\n";
    markdown_content += prose_explanation + "\n\n";
    
    markdown_content += "### Code Context Graph (CCG) \n\n";
    markdown_content += "The following diagram illustrates the call relationships between key functions and modules, showing the flow from the CLI entry point (`cli.py: main`) through the core logic.\n\n";
    markdown_content += "\n```mermaid\n" + diagram_code + "\n```\n\n";
    
    markdown_content += "## 3. Detailed Module Analysis\n\n";
    
    # Iterate through analyzed files
    for filepath, data in ccg_data.items() {
        markdown_content += "---\n\n";
        markdown_content += "### File: `" + filepath + "`\n\n";
        markdown_content += "**Description:** " + data.get("docstring", "No docstring found.") + "\n\n";
        
        markdown_content += "#### Key Components and Dependencies\n";
        
        # Classes
        if (data.get("classes")) {
            markdown_content += "- **Classes:**\n";
            for cls in data.get("classes") {
                markdown_content += "    - **" + cls.get("name") + "**: " + cls.get("docstring", "No description.") + " *Methods: " + cls.get("methods").join(", ") + "*\n";
            }
        }
        
        # Functions
        if (data.get("functions")) {
            markdown_content += "- **Functions:**\n";
            for func in data.get("functions") {
                calls_str = func.get("calls").join(", ");
                markdown_content += "    - **" + func.get("name") + "()**: Role: *" + func.get("type") + "*. Calls: [" + calls_str + "]\n";
            }
        }
        
        markdown_content += "\n";
    }
    
    # --- 3. Save the final document (Calls Python utility) ---
    py_mod::save_final_doc(filepath=ret.doc_filepath, content=markdown_content);
    
    std.log("DocGenie completed. Markdown is generated.");
}
pip install jaseci jaseci_serv
mkdir -p agentic_codebase_genius/jac_agents
mkdir -p agentic_codebase_genius/python_modules
cd agentic_codebase_genius
# Run from the root of the 'agentic_codebase_genius' directory
python python_modules/api_server.py
# Codebase Documentation: MOCK-LOG-PARSER-CLI

## 1. Project Overview

### README Summary

The **Log Parser CLI** is a simple Python utility that converts raw web server logs into clean JSON format. Its customizable pattern matching makes it flexible for integration into log aggregation pipelines.

## 2. System Architecture and Flow

The system architecture is divided into three logical layers. The **CLI Layer** (`cli.py`) handles execution and orchestration. The **Core Parsing Layer** (`log_parser/core.py`) contains the central `LogParser` class, which holds the complex regex and validation logic. Finally, the **Utility Layer** (`log_parser/utils.py`) provides common services, such as timestamp conversion. This separation ensures maintainability and clear responsibilities.

### Code Context Graph (CCG) 

The following diagram illustrates the call relationships between key functions and modules, showing the flow from the CLI entry point (`cli.py: main`) through the core logic.

```mermaid
graph TD
    A[cli.py: main()] --> B(LogParser.__init__)
    A --> C(parser.parse_line)
    A --> D(format_output)
    C --> E(log_parser/utils.py: get_timestamp)
    D --> F(json.dumps)
    subgraph Core Layer (log_parser/core.py)
        B
        C
        D
    end
    

