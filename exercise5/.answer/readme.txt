# GNU Make Lab Exercise Solutions

#==========================================================================
# Exercise 1: Make Syntax Basics - Solution
#==========================================================================

# Compile main.cpp into hello executable
hello: main.cpp
	g++ -o hello main.cpp

# Remove the executable
clean:
	rm -f hello

#==========================================================================
# Exercise 2: GNU Make Rules Practice - Solution  
#==========================================================================

# Link object files to create final executable
calculator: main.o math_utils.o
	g++ -o calculator main.o math_utils.o

# Compile main.cpp (depends on math_utils.h)
main.o: main.cpp math_utils.h
	g++ -c main.cpp

# Compile math_utils.cpp (depends on its header)
math_utils.o: math_utils.cpp math_utils.h
	g++ -c math_utils.cpp

# Clean up generated files
clean:
	rm -f *.o calculator

#==========================================================================
# Exercise 3: GNU Make Variables Practice - Solution
#==========================================================================

# Variable definitions
CXX = g++
CXXFLAGS = -Wall -std=c++11
TARGET = string_processor
OBJECTS = main.o string_utils.o
SOURCES = main.cpp string_utils.cpp

# Default target
all: $(TARGET)

# Link object files using variables
$(TARGET): $(OBJECTS)
	$(CXX) $(CXXFLAGS) -o $(TARGET) $(OBJECTS)

# Compile main.cpp
main.o: main.cpp string_utils.h
	$(CXX) $(CXXFLAGS) -c main.cpp

# Compile string_utils.cpp
string_utils.o: string_utils.cpp string_utils.h
	$(CXX) $(CXXFLAGS) -c string_utils.cpp

# Clean up
clean:
	rm -f $(OBJECTS) $(TARGET)

#==========================================================================
# Exercise 4: GNU Make Functions Practice - Solution
#==========================================================================

# Variables using functions
CXX = g++
CXXFLAGS = -Wall -std=c++11
SOURCES = $(wildcard *.cpp)
OBJECTS = $(patsubst %.cpp,%.o,$(SOURCES))
TARGET = $(basename $(notdir $(PWD)))_demo

# Default target
all: $(TARGET)

# Link all object files
$(TARGET): $(OBJECTS)
	$(CXX) $(CXXFLAGS) -o $(TARGET) $(OBJECTS)

# Pattern rule for object files
%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $< -o $@

# Debug build with additional flags
debug: CXXFLAGS += -g -DDEBUG
debug: $(TARGET)

# Clean up generated files
clean:
	rm -f $(OBJECTS) $(TARGET)

# Help target
help:
	@echo "Available targets:"
	@echo "  all     - Build the project (default)"
	@echo "  debug   - Build with debug information"
	@echo "  clean   - Remove all generated files"
	@echo "  help    - Show this help message"
	@echo ""
	@echo "Source files: $(SOURCES)"
	@echo "Object files: $(OBJECTS)"
	@echo "Target: $(TARGET)"

#==========================================================================
# Exercise 5: .PHONY Targets Practice - Solution
#==========================================================================

# Declare phony targets
.PHONY: all clean test install help debug release

# Variables
CXX = g++
CXXFLAGS = -Wall -std=c++11
DEBUG_FLAGS = -g -DDEBUG
RELEASE_FLAGS = -O2 -DNDEBUG
SOURCES = main.cpp project.cpp
OBJECTS = $(SOURCES:.cpp=.o)
TARGET = project_manager

# Default target
all: $(TARGET)

# Build the main target
$(TARGET): $(OBJECTS)
	$(CXX) $(CXXFLAGS) -o $(TARGET) $(OBJECTS)

# Pattern rule for object files
%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c $< -o $@

# Debug build
debug: CXXFLAGS += $(DEBUG_FLAGS)
debug: clean $(TARGET)
	@echo "Debug build completed"

# Release build  
release: CXXFLAGS += $(RELEASE_FLAGS)
release: clean $(TARGET)
	@echo "Release build completed"

# Run tests - will always execute because of .PHONY
test: $(TARGET)
	@echo "Running test suite..."
	@./$(TARGET)
	@echo "All tests completed successfully!"

# Install the program - will always execute because of .PHONY
install: $(TARGET)
	@echo "Installing $(TARGET)..."
	@echo "Would copy $(TARGET) to /usr/local/bin/ (simulation)"
	@echo "Installation complete!"

# Clean up - will always execute because of .PHONY
clean:
	@echo "Cleaning up build files..."
	rm -f $(OBJECTS) $(TARGET)
	@echo "Clean completed"

# Show help - will always execute because of .PHONY
help:
	@echo "GNU Make Project Manager"
	@echo "======================="
	@echo "Available targets:"
	@echo "  all     - Build the project (default)"
	@echo "  debug   - Build with debug flags (-g -DDEBUG)"
	@echo "  release - Build with optimization (-O2 -DNDEBUG)"
	@echo "  test    - Run the test suite"
	@echo "  install - Install the program"
	@echo "  clean   - Remove all build files"
	@echo "  help    - Show this help message"
	@echo ""
	@echo "Project info:"
	@echo "  Sources: $(SOURCES)"
	@echo "  Objects: $(OBJECTS)"
	@echo "  Target:  $(TARGET)"

#==========================================================================
# Additional Notes for Students:
#==========================================================================

# Key Make Concepts Demonstrated:
# 
# 1. Basic Syntax: target: dependencies \n\t commands
# 2. Variables: CXX, CXXFLAGS, TARGET, etc.
# 3. Automatic Variables: $<, $@, $^
# 4. Functions: wildcard, patsubst, basename, notdir
# 5. Pattern Rules: %.o: %.cpp
# 6. .PHONY: For targets that don't create files
# 7. Conditional Assignment: CXXFLAGS += $(DEBUG_FLAGS)
#
# Common Makefile Mistakes to Avoid:
# - Using spaces instead of tabs for commands
# - Forgetting .PHONY for action targets
# - Not handling header dependencies properly
# - Hardcoding file names instead of using variables
#
# Best Practices Shown:
# - Use variables for maintainability
# - Declare .PHONY targets at the top
# - Use pattern rules to reduce repetition  
# - Include help target for user guidance
# - Use @ to suppress command echoing for clean output