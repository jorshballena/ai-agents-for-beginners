# GitHub Copilot Instructions

## Code Review Focus

### MQL5 Expert Advisor Specific Guidelines

1. **Memory Management**
   - Check for array bounds validation
   - Verify proper ArrayFree() usage
   - Monitor dynamic array growth

2. **Trading Logic**
   - Validate division by zero protections
   - Check SL/TP calculations
   - Verify lot size normalization

3. **Performance**
   - Flag excessive data copying
   - Check for unnecessary loops
   - Validate indicator buffer usage

4. **Error Handling**
   - Verify CopyBuffer() return checks
   - Check for invalid handle usage
   - Validate broker-specific parameters

5. **Best Practices**
   - Use helper functions to reduce duplication
   - Implement proactive memory cleanup
   - Add comprehensive logging in debug mode

## Review Checklist

- [ ] No division by zero
- [ ] Arrays bounds checked
- [ ] Memory properly freed
- [ ] Error handling comprehensive
- [ ] Performance optimized
- [ ] Broker compatibility verified
