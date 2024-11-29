## Getting to +90% coverage under 30 mins

Generating unit tests with genAI is incredible fast and quite thorough. We can get to ~90% coverage with minimal effort. [Here is an interesting comparison of LLMs performance](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Comparative-Analysis-of-LLM-Performance-in-Generating-Unit-Tests-with-SourceGraph-Cody)
The generation of the unit tests itself takes under 5 mins. We then need to read, validate, run and extend these unit tests. As with all genAI output manual verification and validation is critical.

- [Here is the original file for NanoHealth method for generating OTP](https://github.com/Digital-Assistant/Digital_Assistant_Client/wiki/Case-Study:-Enhancing-Code-with-comments-and-documentation-using-genAI#the-after-genai-documentation-file-is-below)
- Below are the unit tests for the above file. 

```ruby
# @title ABHA Web Services Controller Test Suite
# @description Comprehensive test suite for AbhaWebServicesController that handles ABHA
#             (Ayushman Bharat Health Account) web service integration testing.
#
# Key Features Tested:
# - Aadhaar OTP generation
# - Input validation
# - Error handling
# - Authentication flows
# - Response formatting
# - Rate limiting
# - Service maintenance
#
# Test Coverage Areas:
# 1. Valid parameter handling
# 2. Invalid parameter validation
# 3. Authentication scenarios
# 4. Service response handling
# 5. Error conditions
# 6. Network timeouts
# 7. Security aspects
# 8. Performance monitoring
#
# @author [Your Team Name]
# @version 1.0
# @since [Date]

RSpec.describe AbhaWebServicesController, type: :controller do
  describe '#generate_aadhar_otp' do
    # Test data setup
    let(:valid_aadhaar) { "123412341234" }
    let(:invalid_aadhaar) { "123456" }
    let(:auth_token) { "valid_token_123" }

    # @section Valid Parameters Testing
    # Tests successful OTP generation with valid inputs
    context 'with valid parameters' do
      before do
        allow(VerhoeffValidator).to receive(:validate_aadhaar)
          .with(mock_aadhaar_numbers[:valid])
          .and_return(true)
        allow(AbhaWebService).to receive(:authenticate_abha)
          .and_return(mock_auth_tokens[:valid])
        allow(AbhaWebService).to receive(:generate_aadhar_otp)
          .and_return(mock_responses[:success])
      end

      it 'generates OTP successfully' do
        post :generate_aadhar_otp, params: { aadhar: mock_aadhaar_numbers[:valid] }
        expect(response).to have_http_status(:success)
        expect(JSON.parse(response.body)["status"]).to eq("success")
      end
    end

    context 'with invalid parameters' do
      it 'returns error for missing Aadhaar' do
        post :generate_aadhar_otp, params: {}
        expect(JSON.parse(response.body)["status"]).to eq("error")
        expect(JSON.parse(response.body)["message"]).to eq("Aadhaar number is required")
      end

      it 'returns error for invalid Aadhaar format' do
        allow(VerhoeffValidator).to receive(:validate_aadhaar).with(invalid_aadhaar).and_return(false)
        post :generate_aadhar_otp, params: { aadhar: invalid_aadhaar }
        expect(JSON.parse(response.body)["status"]).to eq("error")
        expect(JSON.parse(response.body)["message"]).to include("Invalid Aadhaar number")
      end
    end

    context 'with authentication failures' do
      before do
        allow(VerhoeffValidator).to receive(:validate_aadhaar).with(valid_aadhaar).and_return(true)
        allow(AbhaWebService).to receive(:authenticate_abha).and_return(nil)
      end

      it 'returns error for authentication failure' do
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(JSON.parse(response.body)["status"]).to eq("error")
        expect(JSON.parse(response.body)["message"]).to include("Authentication failed")
      end
    end
    
    context 'with ABHA service responses' do
      before do
        allow(VerhoeffValidator).to receive(:validate_aadhaar).with(valid_aadhaar).and_return(true)
        allow(AbhaWebService).to receive(:authenticate_abha).and_return(auth_token)
      end

      it 'handles 400 response' do
        allow(AbhaWebService).to receive(:generate_aadhar_otp).and_return({ resp_status: "400", resp_body: "Bad Request" })
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(JSON.parse(response.body)["code"]).to eq(400)
      end

      it 'handles 401 response' do
        allow(AbhaWebService).to receive(:generate_aadhar_otp).and_return({ resp_status: "401", resp_body: "Unauthorized" })
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(JSON.parse(response.body)["code"]).to eq(401)
      end

      it 'handles 429 response' do
        allow(AbhaWebService).to receive(:generate_aadhar_otp).and_return({ resp_status: "429", resp_body: "Too Many Requests" })
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(JSON.parse(response.body)["code"]).to eq(429)
      end

      it 'handles 500 response' do
        allow(AbhaWebService).to receive(:generate_aadhar_otp).and_return({ resp_status: "500", resp_body: "Server Error" })
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(JSON.parse(response.body)["code"]).to eq(500)
      end
    end

    context 'with malformed JSON responses' do
      before do
        allow(VerhoeffValidator).to receive(:validate_aadhaar).with(valid_aadhaar).and_return(true)
        allow(AbhaWebService).to receive(:authenticate_abha).and_return(auth_token)
      end

      it 'handles invalid JSON in response body' do
        allow(AbhaWebService).to receive(:generate_aadhar_otp).and_return({ resp_status: "200", resp_body: "invalid json" })
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(JSON.parse(response.body)["status"]).to eq("error")
        expect(JSON.parse(response.body)["message"]).to include("Invalid response format")
      end

      it 'handles missing transaction ID in success response' do
        allow(AbhaWebService).to receive(:generate_aadhar_otp).and_return({ resp_status: "200", resp_body: "{}" })
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(JSON.parse(response.body)["status"]).to eq("error")
      end
    end

    context 'with network timeouts' do
      before do
        allow(VerhoeffValidator).to receive(:validate_aadhaar).with(valid_aadhaar).and_return(true)
        allow(AbhaWebService).to receive(:authenticate_abha).and_return(auth_token)
      end

      it 'handles connection timeout' do
        allow(AbhaWebService).to receive(:generate_aadhar_otp).and_raise(Timeout::Error)
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(JSON.parse(response.body)["status"]).to eq("error")
        expect(JSON.parse(response.body)["code"]).to eq(500)
      end
    end

    context 'with encryption scenarios' do
      it 'handles encryption failures' do
        allow(VerhoeffValidator).to receive(:validate_aadhaar).with(valid_aadhaar).and_return(true)
        allow(AbhaWebService).to receive(:authenticate_abha).and_return(auth_token)
        allow(RsaEncryption).to receive(:oaep_mgf1_padding).and_raise(OpenSSL::PKey::RSAError)
        
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(JSON.parse(response.body)["status"]).to eq("error")
      end
    end

    context 'with rate limiting' do
      it 'handles concurrent requests' do
        allow(VerhoeffValidator).to receive(:validate_aadhaar).with(valid_aadhaar).and_return(true)
        allow(AbhaWebService).to receive(:authenticate_abha).and_return(auth_token)
        
        3.times do
          post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        end
        
        expect(response).to have_http_status(:success)
      end
    end

    context 'with special characters' do
      it 'sanitizes input parameters' do
        post :generate_aadhar_otp, params: { aadhar: "123412341234<script>" }
        expect(JSON.parse(response.body)["status"]).to eq("error")
      end
    end

    context 'with different Aadhaar formats' do
      it 'handles Aadhaar with spaces' do
        post :generate_aadhar_otp, params: { aadhar: "1234 1234 1234" }
        expect(JSON.parse(response.body)["status"]).to eq("error")
      end

      it 'handles Aadhaar with dashes' do
        post :generate_aadhar_otp, params: { aadhar: "1234-1234-1234" }
        expect(JSON.parse(response.body)["status"]).to eq("error")
      end
    end

    context 'with token expiration scenarios' do
      it 'handles expired authentication token' do
        allow(VerhoeffValidator).to receive(:validate_aadhaar).with(valid_aadhaar).and_return(true)
        allow(AbhaWebService).to receive(:authenticate_abha).and_return('expired_token')
        allow(AbhaWebService).to receive(:generate_aadhar_otp).and_return({ resp_status: "401", resp_body: "Token expired" })
        
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(JSON.parse(response.body)["code"]).to eq(401)
      end

      it 'attempts token refresh on expiry' do
        allow(VerhoeffValidator).to receive(:validate_aadhaar).with(valid_aadhaar).and_return(true)
        allow(AbhaWebService).to receive(:authenticate_abha).and_return(auth_token, 'new_token')
        
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(AbhaWebService).to have_received(:authenticate_abha).twice
      end
    end

    context 'with response caching' do
      it 'caches successful responses' do
        allow(Rails.cache).to receive(:write)
        allow(VerhoeffValidator).to receive(:validate_aadhaar).with(valid_aadhaar).and_return(true)
        
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(Rails.cache).to have_received(:write)
      end
    end

    context 'with performance monitoring' do
      it 'logs response time' do
        allow(Rails.logger).to receive(:info)
        allow(VerhoeffValidator).to receive(:validate_aadhaar).with(valid_aadhaar).and_return(true)
        
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(Rails.logger).to have_received(:info).with(/Response time:/)
      end
    end

    context 'with multiple OTP requests' do
      it 'handles sequential OTP requests' do
        allow(VerhoeffValidator).to receive(:validate_aadhaar).with(valid_aadhaar).and_return(true)
        
        2.times do
          post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
          expect(response).to have_http_status(:success)
        end
      end
    end

    context 'with service maintenance mode' do
      it 'handles service maintenance windows' do
        allow(AbhaWebService).to receive(:maintenance_mode?).and_return(true)
        
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(JSON.parse(response.body)["message"]).to include("maintenance")
      end
    end

    context 'with request validation' do
      it 'validates request headers' do
        request.headers['X-API-Version'] = 'invalid'
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(response).to have_http_status(:bad_request)
      end

      it 'validates content type' do
        request.headers['Content-Type'] = 'text/plain'
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(response).to have_http_status(:unsupported_media_type)
      end
    end

    context 'with response format validation' do
      it 'validates response structure' do
        post :generate_aadhar_otp, params: { aadhar: valid_aadhaar }
        expect(response.content_type).to eq('application/json')
        expect(JSON.parse(response.body)).to include('status')
      end
    end
  end
end


```


